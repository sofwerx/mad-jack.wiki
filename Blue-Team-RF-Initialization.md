# Operation

After all the components are installed and configured as per the instructions listed in the RF Setup tab, you will be need to access the Docker container to view and edit any implementations into the already pre-ran GammaRF. To do this you need a open terminal window within the machine that has the container of GammaRF or SSH access to that same machine from another machine. 
* Once the machine is accessed, the first step is identifying the right container (which would be running GammaRF) by running `docker ps`. Through using that command you are presented with a list of all the container and their list of information. 
* Copying the container ID of the one described as GammaRF is the next step. 
* Next we need to enter the said container and view the running process which will allow you to edit and configure GammaRF to your needs. This is done by the following two commands:
`docker exec -ti gammarf bash`

   `screen -x`