# Setup

## Local PC setup

### VSCode
Install VSCode extension `Remote VSCode` and follow instructions to startup on vscode boot.

### WSL
Write a startup script to automatically do the job for you

`sshrmate.sh`
```shell
# attempt to setup a user-friendly edit mode
# example :
# $ ./sshrmate <machine name> <rmate port> <use X11 forwarding>
# $ ./sshrmate tibia 

HOST=${1:-essonne}
PORT=${2:-52698}
USEDISPLAY=${3:-1}

if [ $USEDISPLAY = 1 ]
then
        echo "setting X11 forwarding - ensure X server is running"
        GRAPHOPTION=-X
        DISPLAY=localhost:0.0
        export DISPLAY
else
        GRAPHOPTION=""
fi

echo "connecting to $HOST with rmate port $PORT"

ssh $GRAPHOPTION -R 52698:127.0.0.1:$PORT gregoire.roussel@$HOST.polytechnique.fr -t "cd 560/project/;tmux a||tmux;echo succesfully connected - rmate on port $PORT;sh -i"

```

#### Optionnal - setup X11 server

install Vcxsrv server to enable X11 forwarding (see images, etc...)

## Remote server setup

Create a folder in your home directory that will host rmate bash script
add this folder to your path by adding into `.bashrc` : 
```
# add rmate to remote-edit files
PATH=$PATH:~/rmate
export PATH
```

# Use

simply type `rmate file`and it will get opened in your VSCode




