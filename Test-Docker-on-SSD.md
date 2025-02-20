After migrating the Docker directory to an SSD during system setup, it is reasonable to test whether the migration was successful.  
Follow these steps to verify the disk usage:

1. Open a terminal to monitor disk usage while pulling a Docker image:

   ```sh
   watch -n1 df
   ```

2. Open a second terminal and start pulling a Docker image:

   ```sh
   docker pull ubuntu:22.04
   ```

3. In the first terminal, observe that the disk usage on `/ssd` increases as the container image is downloaded and extracted.  
   Verify the downloaded image by listing Docker images:

   ```sh
   docker image ls
   ```
   
   Example output:

   ```sh
   REPOSITORY                  TAG       IMAGE ID       CREATED        SIZE
   ubuntu                      22.04     981912c48e9a   4 months ago   69.2MB
   ```