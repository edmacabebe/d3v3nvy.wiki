By [Edison Macabebe](edmacabebe@gmail.com) || [look me up in my linkedin](https://www.linkedin.com/in/edison-macabebe-31709b35/)

At this stage, I hope and assume that the MarkLogic server is either already installed in their local dev environment or it is deployed as a docker image in a container platform. Otherwise, I recommend the developer to go to the [MarkLogic developer site](developer.marklogic.com), download the latest ML server binary, and follow [ML instructions on how to install](https://docs.marklogic.com/guide/installation/procedures) ML server in their local. Note, this writer is personally biased for the latest CentOs installed in a 4-8 core bare-metal or VM with 16-32 Gb RAM and 500 Gb disk. 

If the developer opts to run it as a container in docker, with the assumption that this project is already git cloned and docker is already installed, I suggest the developer to go to the folder, 

DEV.LOCAL/platform/MarkLogic, move/copy the ML.rpm to this folder under tmp. Then rename it to MarkLogic.rpm. The developer may then invoke, make build. This will in-effect build the docker image for ML automatically.


We've made extra lengths to make the life of developers easier when we will eventually hand this project down to them. 











[Prev:An Agnostic Schema Pattern](https://github.com/edmacabebe/d3v3nvy/wiki/An-Agnostic-Schema-Pattern)  <<------->> [Next:]()