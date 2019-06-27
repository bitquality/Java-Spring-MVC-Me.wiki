`ssh <servername>`

`docker ps`

Above command will list out the instances

Look for “the job or service” and get the container ID (edited) 

`docker exec -it 1abc234j2342 bash`

Check if you can access the job or service by running

`curl http://servername/api/health-check`
and then

`curl http://servername/jonpathapi`