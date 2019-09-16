## What is HDF5?
HDF5 is a great way to save data to disk. Standing for Hierarchical Data Format, it allows you to save large amounts of data in a highly efficient binary, while making it very easy to organize the data in a meaningful way using tables and metadata attributes etc. It also comes with APIs for most common programming languages. However, using it in C++ can be quite cumbersome, which is why [HDFql](http://www.hdfql.com/) is a nice alternative. This is essentially a way to use SQL scripting to use HDF within your project.

## Installation
Download the project from the HDFql website and copy it to where you want (eg /usr/local/hdfql-x.x.x). If you decide to use it in C++, you will need to add the headers (/usr/local/hdfql-x.x.x/include) and the library directory (/usr/local/hdfql-x.x.x/wrapper/cpp) to your project. Here is an example CMakeLists.txt:

```
cmake_minimum_required(VERSION 3.2)
project(project_name)
add_compile_options(-std=c++11)

set(HDFQL_ROOT "path/to/hdfql-2.1.0")
include_directories(${HDFQL_ROOT}/include)
set(CMAKE_BUILD_TYPE Release)
set(CMAKE_CXX_FLAGS "-std=c++11 -pthread ${CMAKE_CXX_FLAGS}")

cs_add_executable(
    ${PROJECT_NAME}
    # your source file 1
    # your source file 2 
    # ...
)
target_include_directories(${PROJECT_NAME}
    PUBLIC "${HDFQL_ROOT}/include"
)
target_link_libraries(
   ${PROJECT_NAME}
   ${OpenCV_LIBRARIES}
)
target_link_libraries(
   ${PROJECT_NAME}
   "${HDFQL_ROOT}/wrapper/cpp/libHDFql.so"
)
```
##Examples

Here follow a few examples that you can run. In your own code, always make sure you are using the correct datatypes as this can lead to weird errors. HDFql datatypes can be found in the Reference Manual.

### Example 1 - Reading and Writing Data

In this example, we create random amounts of random values and append them to the dataset data/vals a few times. We the read them back again. As you can see, in HDFql we create short scripts, then run them with `HDFql::execute(script)`
```
#include <stdio.h>
#include <random>
#include <HDFql.hpp>

int main (int argc, const char * argv[]) {
	char script[1024];
	int total_added = 0;
	std::random_device rd;
	std::mt19937 eng(rd());
	std::uniform_int_distribution<> dist_vals(0, 450);
	std::uniform_int_distribution<> dist_len(10, 30);
	const int fixed_buffer_size = 10000;

    //Create the file and overwrite it if it exists (TRUCATE keyword)
    HDFql::execute("CREATE TRUNCATE FILE /tmp/test_random.h5");
    HDFql::execute("USE FILE /tmp/test_random.h5");
    HDFql::execute("CREATE CHUNKED DATASET data/vals AS INT(0 TO UNLIMITED)");

    //Write random values to the HDF5
    for(int i = 0; i < 5; i++)
    {
    	//Append Random data once
    	const int num_values = dist_len(eng);
    	std::vector<int> vals(fixed_buffer_size);


        sprintf(script, "ALTER DIMENSION data/vals TO +%d", num_values);
        HDFql::execute(script);

        for(int j=0; j<num_values; j++)
		{
			const int value = dist_vals(eng);
			vals.at(j) = value;
		}
        sprintf(script, "INSERT INTO data/vals(-%d:1:1:%d) VALUES FROM MEMORY %d",
        		num_values, num_values, HDFql::variableTransientRegister(vals.data()));
        HDFql::execute(script);
        HDFql::execute("FLUSH");

        total_added += num_values;
        std::cout << i << ": added = " << num_values << " (total="
        		<< total_added << ")" << std::endl;
    }
    HDFql::execute("CLOSE FILE");

    //Read the data back
    long long data_dim = 0;
	HDFql::execute("USE FILE /tmp/test_random.h5");
	sprintf(script, "SHOW DIMENSION data/vals INTO MEMORY %d",
			HDFql::variableTransientRegister(&data_dim));
	HDFql::execute(script);
	std::cout << "Has " << data_dim << " elements" << std::endl;

	//Make sure that your array always has the correct data type
	std::vector<int32_t> data_read(data_dim);
	sprintf(script, "SELECT FROM data/vals INTO MEMORY %d",
			HDFql::variableTransientRegister(data_read.data()));
	HDFql::execute(script);
	for(int i=0; i<data_dim; i++)
	{
		std::cout << data_read.at(i) << std::endl;
	}
	HDFql::execute("CLOSE FILE");
}
```

### Example 2 - Reading and Writing an Image to HDF5

In this example, you need to make sure you have an image called '/tmp/lena.jpg'. Then we will write then read the image to HDF5. This example shows how to use 2 and 3-dimensional data (if you choose to save as 3-channel color image).
```
#include <iostream.h>
#include <HDFql.hpp>
#include <opencv2/core/core.hpp>
#include <opencv2/highgui/highgui.hpp>

int main (int argc, const char * argv[]) {
    char script[1024];

    //Create HDF5 file and group "test"
    HDFql::execute("CREATE TRUNCATE FILE /tmp/test.h5");
    HDFql::execute("USE FILE /tmp/test.h5");
    HDFql::execute("CREATE GROUP test");

    //==== Load Image, save it to test.h5/test/image ====
    //Choose color or grayscale
    //cv::ImreadModes read_mode = cv::IMREAD_GRAYSCALE;
    cv::ImreadModes read_mode = cv::IMREAD_COLOR;
    cv::Mat img = cv::imread("/tmp/lena.jpg", read_mode);
    cv::Size size(img.size());
    int num_pixels = size.width*size.height*img.channels();

    cv::imshow("image", img);
    cv::waitKey();

    sprintf(script, "CREATE DATASET test/image AS UNSIGNED TINYINT(%d) "
        "VALUES FROM MEMORY %d", num_pixels,
            HDFql::variableTransientRegister(img.data));
    HDFql::execute(script);
    HDFql::execute("CLOSE FILE");

    //==== Load HDF5, and load saved image data to a new cv::Mat image ====
    HDFql::execute("USE FILE /tmp/test.h5");
    cv::Mat img_loaded;
    if(read_mode == cv::IMREAD_COLOR)
    {
        img_loaded = cv::Mat::zeros(size, CV_8UC3);
    } else
    {
        img_loaded = cv::Mat::zeros(size, CV_8UC1);
    }
    std::cout << "size = " << img_loaded.size() << ", type = " << img_loaded.type() 
        << ", channels = " << img_loaded.channels() <<std::endl;

    sprintf(script, "SELECT FROM test/image INTO MEMORY %d",
        HDFql::variableTransientRegister(img_loaded.data));
    HDFql::execute(script);
    HDFql::execute("CLOSE FILE");

    cv::imshow("loaded image", img_loaded);
    cv::waitKey();
}
```
### Example 3 - Attributes

As mentioned, you can add metadata to your data tables in HDF5, called attributes. In this example we add an attribute called "channels" to our data and then read it back again.
```
#include <stdio.h>
#include <HDFql.hpp>

int main (int argc, const char * argv[]) {
	char script[1024];
	//Create the HDF5 file and the group "test"
	HDFql::execute("CREATE TRUNCATE FILE /tmp/test_attribute.h5");
	HDFql::execute("USE FILE /tmp/test_attribute.h5");
	HDFql::execute("CREATE GROUP test");

	//Generate some arbitrary data and place it in test/data
	int data_length = 1000;
	int data[data_length];
	for(int i=0; i<data_length; i++) {data[i] = i;}
	sprintf(script, "CREATE DATASET test/data AS INT(%d) VALUES FROM MEMORY %d",
		data_length, HDFql::variableTransientRegister(data));
	HDFql::execute(script);

	//Create an attribute called "channels" and give it an arbitrary value of 11
	HDFql::execute("CREATE ATTRIBUTE test/data/channels AS INT VALUES(11)");

	//Show the attribute
	HDFql::execute("SELECT FROM test/data/channels");
	//Try to move the cursor to the attribute
	HDFql::cursorFirst();
	//If that worked, print the attribute contents
	if(HDFql::cursorGetInt())
	{
		std::cout << "Attribute channels = " << *HDFql::cursorGetInt() << std::endl;
	} else
	{
		std::cout << "Couldn't find attribute" << std::endl;
	}

	HDFql::execute("CLOSE FILE");
}
```