## Bleeding-edge Testing  

The _bleeding-edge_ development tag **edge** is the next **Docker** tag release(s).  This means that, during its lifetime, the **edge** source will undergo many modifications before it becomes useful.  

For the _very brave_, if an _edge_ tag is available, the following  instructions will download, rename and install the _edge_ version.  

Good luck.  Please remember that just because it is named **9.5.1** does **not** mean that it is no longer bleeding-**edge**. Don't expect it to work.

**debian-firefox:edge**  

#### Download and Re-tag  
<ul>

**edge** is the **Docker** tag for the **GitHub** development version, and future **Docker** release tag, **9.5.1**.

    docker pull ewsdocker/debian-firefox:edge
    docker tag ewsdocker/debian-firefox:edge ewsdocker/debian-firefox:9.5.1
    docker run --rm \
               -v ${HOME}/bin:/userbin \
               -v ${HOME}/.local:/usrlocal \
               -e LMS_BASE="${HOME}/.local" \
               -v ${HOME}/.config/docker:/conf \
               -v ${HOME}/.config/docker/debian-firefox-9.5.1:/root \
               --name=debian-firefox-9.5.1 \
           ewsdocker/debian-firefox:9.5.1 lms-setup  

optional step (clean up the **docker images**):

    docker rmi ewsdocker/debian-firefox:edge  

#### Running debian-firefox  
To create and run the container, select **Firefox (9.5.1)** from the _Graphics_ category of any desktop menu, or the following should work from the command-line:

    ~/.local/bin/debian-firefox-9.5.1 &&

</ul>  

### Flashplayer Support  
Flashplayer support is available starting with the _9.5.1_ release.

<ul>  

#### Background  
The Adobe Flashplayer is no longer shipped with Debian 9.  The [FlashPlayer](https://wiki.debian.org/FlashPlayer) page on [Debian Wiki](https://wiki.debian.org) states:
<ul>
  "...Flash will be EOL at the end of 2020 so you should migrate any use of Flash to HTML5 as soon as possible."  
  
</ul>  
That's nice, but it doesn't help the user's of a browser landing on web page loaded with Flash videos and a browser that doesn't support the medium.  

#### Installing Adobe Flashplayer Plugin  
The following post-installation procedure for Firefox installs the latest Adobe Flashplayer plugin.  This procedure can only be performed after the initial Firefox startup, or Firefox will delete the plugin.

<ol>
  <li>
    Start the Firefox container and let the browser complete the startup.
  </li>
  
  <li>
    Execute a console terminal and enter the following command:
    
    docker exec -it debian-firefox-9.5.1 /bin/bash

    to bring up a _bash_ console prompt inside the Firefox container.
    
  </li>
  
  <li>
    Enter the following command to install the Flashplayer plugin:
    
    lmsInstallFlash

  </li>
  
  <li>
    After the installation completes, exit the Firefox container (this will automatically close the console terminal).
  </li>
  
  <li>
    Start the Firefox container and enter the following command in the browser's menu bar  
    
    about:addons  
  </li>

  <li>
   On the Add-ons page, locate <b>Shockwave Flash</b> and change the setting on the right from 
    
    Ask to Activate 
    
   to
    
     Activate Always
  </li>
  
  <li>  
  
   Navigate to the [Adobe Flashplayer test page](http://get.adobe.com/flashplayer/about/).  If the animation at the top of the page is acceptable, the installation is complete. If, however, it is choppy or looks like a slide show, the following steps may help.  
  </li>

  <li>
    Enter the following command in the browser's menu bar
    
    about:preferences
   
  </li>

  <li>
    Scroll down to the section labelled Performance and un-check the following 2 boxes:  
    
    User recommended performance settings  
    Use hardware acceleration when available  

  </li>
</ol>

#### Updating Flashplayer  
Re-running the steps in [Installing Adobe Flashplayer Plugin](EdgeTesting#installing-adobe-flashplayer-plugin), above, will upgrade the plugin to the latest release, if there is one.

#### Known issues
The Flashplayer is not stable and the video has a tendency to jitter from time-to-time, becoming more of a slide show than full motion video.  

Problems with audio have been solved (maybe!).

#### Adobe Software Licensing Agreement
The [Personal Computer Software Licensing Agreement](https://wwwimages2.adobe.com/www.adobe.com/content/dam/acom/en/legal/licenses-terms/pdf/PlatformClients_PC_WWEULA-en_US-20150407_1357.pdf) is available as part of the [Adobe Software Licensing Agreement](https://wwwimages2.adobe.com/www.adobe.com/content/dam/acom/en/legal/licenses-terms/pdf/PlatformClients_PC_WWEULA-en_US-20150407_1357.pdf), from:

    https://wwwimages2.adobe.com/www.adobe.com/content/dam/acom/en/legal/licenses-terms/pdf/PlatformClients_PC_WWEULA-en_US-20150407_1357.pdf

</ul>  
