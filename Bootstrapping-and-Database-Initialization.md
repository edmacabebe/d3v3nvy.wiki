By [Edison Macabebe](edmacabebe@gmail.com) || [look me up in my linkedin](https://www.linkedin.com/in/edison-macabebe-31709b35/)

At this stage, I hope and assume that the MarkLogic server is either already installed in their local dev environment or it is deployed as a docker image in a container platform. Otherwise, I recommend the developer to go to the [MarkLogic developer site](developer.marklogic.com), download the latest ML server binary, and follow [ML instructions on how to install](https://docs.marklogic.com/guide/installation/procedures) ML server in their local. Note, this writer is personally biased for the latest CentOs installed in a 4-8 core bare-metal or VM with 16-32 Gb RAM and 500 Gb disk. 

If the developer opts to run it as a container in docker, with the assumption that this project is already git cloned and docker is already installed, I suggest the developer to go to the folder, 

DEV.LOCAL/platform/MarkLogic, move/copy the ML.rpm to this folder under tmp. Then rename it to MarkLogic.rpm. The developer may then invoke, make build. This will in-effect build the docker image for ML automatically.

So as not to make unnecessary process or resource depletions, ensure that if there is a running MarkLogic service in your local OS, shut it down.  to do so, invoke either the ff:

```
sudo systemctl stop MarkLogic
sudo service MarkLogic stop
```
You are now free to call docker to spin the MarkLogic server image into active service by invoking,
```
docker run --name ml9 -d -p 8000:8000 -p 8001:8001 -p 8002:8002 marklogic9 for a quick trial spin or
docker run --name ml9 -d -p 8000:8000 -p 8001:8001 -p 8002:8002 -p 8070:8070 --privileged=true -v /var/opt/MarkLogic:/var/opt/MarkLogic marklogic9
```
The former command allows you start an ML server all fresh with no data loaded yet in its filesystem in the container. The query console, when accessed as http://localhost:8000 can be viewed with a screen similar to the below

![alt text](../DEV.LOCAL/documents/images/fresh-queryconsole.png)
![MarkLogic Query Console at fresh state](../DEV.LOCAL/documents/images/fresh-queryconsole.png)

The latter command, is preferred because it allows us more flexibility since it provides vis-a-vis local filesystem synchronization with what is running on the MarkLogic container. We'll demonstrate this bit later.  In the meantime, proceed to run bootstrap, initialization and data ingestion script by changing the current working directory to
```
SRC/DATA/IntegraCheck/ then invoke
sh ./deploy.sh local
```
We've made extra lengths to make the life of developers easier when we will eventually hand this project down to them. 

Easy-peasy? Sweet! We'll drill into each of the line in the automated script we've assembled in another blog soon. For the meantime, let's start doing some MarkLogic basic data operations.






[Prev:An Agnostic Schema Pattern](https://github.com/edmacabebe/d3v3nvy/wiki/An-Agnostic-Schema-Pattern)  <<------->> [Next:The Magic of the MarkLogic Query Console](https://github.com/edmacabebe/d3v3nvy/wiki/The-Magic-of-the-MarkLogic-Query-Console)