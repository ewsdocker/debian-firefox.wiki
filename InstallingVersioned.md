## Installing degian-firefox:latest
The information on this page has been designed to get the debian-firefox container built as quickly as possible.  

____  
### Installing debian-firefox  

**NOTE**: The Docker command provided in this quick start is given as an example
and parameters should be adjusted to your need.

Install the debian-firefox docker container and configure the docker host with the following command:
```
docker run --rm \
           -e LMS_BASE="${HOME}/.local" \
           -e LMSBUILD_VERSION="latest"\
           -v ${HOME}/bin:/userbin \
           -v ${HOME}/.local:/usrlocal \
           -v ${HOME}/.config/docker:/conf \
           -v ${HOME}/.config/docker/debian-firefox-latest:/root \
           --name=debian-firefox-latest-setup \
       ewsdocker/debian-firefox lms-setup
```

The install script (above) needs to be run only once each time a new debian-firefox docker container has been installed or updated.  These steps will ensure that the required docker host folders exist.  They will not remove or modify any existing data.  

**ewsdocker/debian-firefox:latest**  
  
    docker run --rm \
               -v ${HOME}/bin:/userbin \
               -v ${HOME}/.local:/usrlocal \
               -e LMS_BASE="${HOME}/.local" \
               -e LMSBUILD_VERSION="latest"\
               -v ${HOME}/.config/docker:/conf \
               -v ${HOME}/.config/docker/debian-firefox-latest:/root \
               --name=debian-firefox-latest \
       ewsdocker/debian-firefox lms-setup  

____  
**ewsdocker/debian-firefox:9.5.0**
  
    docker run --rm \
               -v ${HOME}/bin:/userbin \
               -v ${HOME}/.local:/usrlocal \
               -e LMS_BASE="${HOME}/.local" \
               -v ${HOME}/.config/docker:/conf \
               -v ${HOME}/.config/docker/debian-firefox-9.5.0:/root \
               --name=debian-firefox-9.5.0 \
           ewsdocker/debian-firefox:9.5.0 lms-setup  

____  
## Usage
The following table shows the setting of container value(s):  

<ul>
<table>
 <thead>
  <tr>
   <th>Container Variable</th>
   <th>Suggested value</th>
  </tr>
 </thead>
 <tbody>
  <tr>
   <td valign="top">&nbsp;<b>LMS_BASE</b>&nbsp;</td>
   <td>&nbsp;set to same value as /usrlocal<br>
       &nbsp;(used only for <b>lms-setup</b>)&nbsp;&nbsp;</td>
  </tr>
  <tr>
   <td valign="top">&nbsp;<b>LMSBUILD_VERSION</b>&nbsp;</td>
   <td>&nbsp;(<b>OPTIONAL</b>)<br>
       &nbsp;&nbsp;set to same value as /usrlocal<br>
       &nbsp;&nbsp;(used only for <b>lms-setup</b>)&nbsp;&nbsp;</td>
  </tr>
 </tbody>
</table>
</ul>  

Assuming the values shown above, the following table shows the mapping of the _docker host directories_ to the corresponding _container volumes_:

<ul>
<table>
 <thead>
  <tr>
   <th>Container Volume</th>
   <th>Docker Host Directory</th>
  </tr>
 </thead>
 <tbody>
  <tr>
   <td>/userbin</td>
   <td>~/bin</td>
  </tr>
  <tr>
   <td>/usrlocal</td>
   <td>~/.local</td>
  </tr>
  <tr>
   <td>/conf</td>
   <td>~/.config/docker</td>
  </tr>
  <tr>
   <td>/root</td>
   <td>~/.config/docker/debian-firefox-9.5.0
  </tr>
 </tbody>
</table>
</ul>  

____  
#### <a name="running"></a>Running the installed scripts  

After running the above command script, and using the settings indicated, the docker host directories, mapped as shown in the above tables, will be configured as follows:  

 - the executable scripts have been copied to **~/bin**;  
 - the application desktop file(s) have been copied to **~/.local/share/applications**, and are availablie in any _task bar_ menu;  
 - the associated **debian-firefox-"version"** executable script (shown below) will be found in **~/.local/bin**, and _should_ be customized with proper local volume names;   

____  
**ewsdocker/debian-firefox**  

    docker run -v /etc/localtime:/etc/localtime:ro \
           -e DISPLAY=unix${DISPLAY} \
           -v /tmp/.X11-unix:/tmp/.X11-unix \
           -v ${HOME}/.Xauthority:${HOME}/.Xauthority \
           -v ${HOME}/source:/source \
           -v ${HOME}/.config/docker/debian-firefox-latest/workspace:/workspace \
           -v ${HOME}/.config/docker/debian-firefox-latest:/root \
           --name=debian-firefox-latest \
       ewsdocker/debian-firefox

_____  
**ewsdocker/debian-firefox:9.5.0**
  
    docker run -v /etc/localtime:/etc/localtime:ro \
           -e DISPLAY=unix${DISPLAY} \
           -v /tmp/.X11-unix:/tmp/.X11-unix \
           -v ${HOME}/.Xauthority:${HOME}/.Xauthority \
           -v ${HOME}/source:/source \
           -v ${HOME}/.config/docker/debian-firefox-9.5.0/workspace:/workspace \
           -v ${HOME}/.config/docker/debian-firefox-9.5.0:/root \
           --name=debian-firefox-9.5.0 \
       ewsdocker/debian-firefox:9.5.0  

____  
#### <a name="mapping"></a>Mapping docker host resources to the docker container  

The following is a list of exposed volumes and the intended use.  

Be aware that any **Docker host directory** or **Docker volume** can be mapped to an arbitrary **Docker container directory** in the **docker run** command... this can have disasterous results if mapping overlays a container system directory.  

If a listed **Docker container** volume is not provided, it will default to an internal **Docker container** directory, and will not be persisted between **docker run** commands.  

<ul>
<table border=1>
 <tbody>
  <tr>
    <td><b>/workspace</b></td>
    <td>
      Maps the <b>/workspace</b> directory on the docker <i>container</i> to the user-defined <b>workspace</b> directory on the docker <i>host</i>.
    </td>
  </tr>
  <tr>
    <td colspan=2>
      For example,
      <br><br>
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<b>-v ${HOME}/workspace:/workspace</b>
      <br><br>
      will map the <b>/workspace</b> directory on the docker <i>container</i> to the user's <b>~/workspace</b> directory on the docker <i>host</i>.
    </td>
  </tr>
  <tr><td colspan=2>&nbsp;</td></tr>
  <tr>
    <td ><b>/userbin</b></td>
    <td>
      Maps the <b>/userbin</b> directory on the docker <i>container</i> to the user's <b>~/bin</b> directory on the docker <i>host</i>.
    </td>
  </tr>
  <tr>
    <td colspan=2>
      For example,
      <br><br>
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<b>-v ${HOME}/bin:/userbin</b>
      <br><br>
      will map the <b>/userbin</b> directory on the docker <i>container</i> to the user's <b>~/bin</b> directory on the docker <i>host</i>.
    </td>
  </tr>
 </tbody>
</table>  
</ul>  

____  
#### <a name="persistence"></a>Persistence  

In order to persist the [NetSurf](http://www.netsurf-browser.org/) application state, a location on the docker _host_ must be provided to store the necessary information.  This can be accomplished with the following volume option in the run command:

    -v ${HOME}/.config/docker/debian-firefox-"version":/root  

Since the information is stored in the docker _container_ **/root** directory, this statement maps the user's **~/.config/docker/debian-firefox-"version"** docker _host_ directory to the **/root** directory in the docker _container_.  
____  
#### <a name="timestamps"></a>Timestamps  

It is important to keep the time and date on docker _host_ files that have been created and/or modified by the docker _containter_ synchronized with the docker _host_'s settings. This can be accomplished as follows:

    -v /etc/localtime:/etc/localtime:ro  

____  
#### <a name="about"></a>About the X11 Server / GUI Stack  

The **ewsdocker/debian-firefox** image is built on the [ewsdocker/debian-base-gui](https://github.com/ewsdocker/debian-base-gui/wiki) docker image. This docker images provide the **X11-Server** stack and several **GUI** system elements.  The **X11-Server** stack is configured in the _docker run_ command as follows:

    docker run -e DISPLAY=unix${DISPLAY} \
               -v /tmp/.X11-unix:/tmp/.X11-unix \
               -v ${HOME}/.Xauthority:${HOME}/.Xauthority \

Since these options are _the same for all gui containers_, they should probably be the first options in the docker run command.
____  
[Home&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/ewsdocker/debian-firefox/wiki)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>  Command-line Interface](https://github.com/ewsdocker/debian-firefox/wiki/CommandLineInterface)  
