# Issues with Docker

## Error: "Drive Cannot Be Shared"

This is a windows specific issue related to shared drive permissions.

![Docker Error](images/drive-not-shared-error.png)

Docker will normally prompt for the drive to be shared, as seen below:

![Docker Prompt](images/docker_request_share.png)

If the prompt is not seen then the drive can be manually shared in docker's configuration.

![Docker Share Drive](images/shared-drive.png)

For further information, see the [Docker documentation on shared drives](https://docs.docker.com/docker-for-windows/#shared-drives)

