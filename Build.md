yum install httpd24-libcurl-devel libnghttp2-devel<br/>

cmake3 -D CMAKE_CXX_COMPILER=/opt/rh/devtoolset-7/root/usr/bin/g++ .<br/>
cmake3 -D CMAKE_CXX_COMPILER=/opt/rh/devtoolset-7/root/usr/bin/g++ -D CMAKE_BUILD_TYPE=DEBUG .<br/>

export LD_LIBRARY_PATH=/opt/rh/httpd24/root/lib64:$LD_LIBRARY_PATH<br/>
nohup ./rocketChatMobilePushGateway 1>/dev/null 2>/dev/null &<br/>

rm -f CMakeCache.txt Makefile cmake_install.cmake rocketChatMobilePushGateway<br/>
rm -rf CMakeFiles/<br/>