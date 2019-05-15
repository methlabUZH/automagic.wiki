Here we describe an example how to containerize your matlab script as a Docker image. It's an adapted version of Hugo j. Kuif (UMC Utrecht). The source code can also be found on github: [hjkuijf/wmhchallenge](https://github.com/hjkuijf/wmhchallenge).

The following matlab script runs preprocessing with only PREP

    Code bla bla bla

Since we cannot run the matlab GUI inside a Docker, we need to [create a standalone application from this matlab script](https://ch.mathworks.com/help/compiler/create-and-install-a-standalone-application-from-matlab-code.html). The instructions on the matlab website are quite clear, but some small details:



* Select “_Runtime downloaded from web_”, since we will pre-install the runtime in the Docker container. Hence it does not need to be included.
* Be sure to include all “_Files required for your application_”.

After compilation, you only need the output in the for_redistribution_files_only directory.

**Note:** for this example, we used MATLAB R2017b running on OSX 10.11.6 64bit.

The [Dockerfile](https://github.com/hjkuijf/wmhchallenge/blob/master/Dockerfile.matlab) should use the correct CentOS version, install the matlab runtime, and add the compiled script. Hence the Dockerfile looks like:

    Code bla bla bla

The middle block of code downloads and installs the matlab runtime and correctly updates the environment variables. Please note: combine all RUN-commands into a single statement and be sure to include the clean-up (rm)! The final ADD command copies our compiled code into the container at the location /wmhseg_example. Finally we chmod the executable, so we can run it.

With the following command, we build a Docker container from our Dockerfile and the compiled matlab code:

    docker build -f Dockerfile -t [NAME] .

Once your container is ready, you can run it with the following command:

    docker run -dit -v [TEST-ORIG]:/input/orig:ro -v [TEST-PRE]:/input/pre:ro -v /output wmhchallenge/[TEAM-NAME]

The -v options map the input folder into the container at /input, read-only. The last -v creates an output directory.

This command outputs the Container ID, which you can also look up with:

    docker ps

Next, we will execute the example matlab script:

    docker exec [CONTAINER-ID] /wmhseg_example/example

Since this script is quite small, it doesn’t take long to finish. Next we copy the output from the container to our local machine:

    docker cp [CONTAINER-ID]:/output [RESULT-LOCATION]

Finally, we shut down the running container. This also removes the created /output folder and any other changes made to the container.

    docker rm -v [CONTAINER-ID]