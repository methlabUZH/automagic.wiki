Here we describe an example how to containerize your matlab script as a Docker image.

The following matlab script runs preprocessing with only PREP


Since we cannot run the matlab GUI inside a Docker, we need to [create a standalone application from this matlab script](https://ch.mathworks.com/help/compiler/create-and-install-a-standalone-application-from-matlab-code.html). The instructions on the matlab website are quite clear, but some small details:



    Select “Runtime downloaded from web”, since we will pre-install the runtime in the Docker container. Hence it does not need to be included.
    Be sure to include all “Files required for your application”.

After compilation, you only need the output in the for_redistribution_files_only directory.

Note: for this example, I used MATLAB R2016a running on CentOS 7 64bit.

The Dockerfile should use the correct CentOS version, install the matlab runtime, and add our compiled script. Hence the Dockerfile looks like: