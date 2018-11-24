### ewsdocker/debian-firefox  
**Firefox-esr in a Docker image.**  
____
## Table of Contents

   * [debian-firefox](https://github.com/ewsdocker/debian-firefox/wiki/)  
      * [Newest Version](https://github.com/ewsdocker/debian-firefox/wiki/Home#newest-version)
      * [Overview](https://github.com/ewsdocker/debian-firefox/wiki/Home#overview)  


   * [Quick Start - latest release](https://github.com/ewsdocker/debian-firefox/wiki/QuickStart)
      * [Installing debian-firefox](https://github.com/ewsdocker/debian-firefox/wiki/QuickStart#installing-debian-firefox)
         * [Usage](https://github.com/ewsdocker/debian-firefox/wiki/QuickStart#usage)
         * [Environment Variables](https://github.com/ewsdocker/debian-firefox/wiki/QuickStart#environment-variables)
         * [Data Volumes](https://github.com/ewsdocker/debian-firefox/wiki/QuickStart#data-volumes)
      * [Running debian-firefox](https://github.com/ewsdocker/debian-firefox/wiki/QuickStart#running-debian-firefox)
         * [Mapping run-time resources](https://github.com/ewsdocker/debian-firefox/wiki/QuickStart#mapping-run-time-resources)  
            * [Mapping Data Volumes](https://github.com/ewsdocker/debian-firefox/wiki/QuickStart#mapping-data-volumes)  
         * [Persistence](https://github.com/ewsdocker/debian-firefox/wiki/QuickStart#persistence)
         * [Timestamps](https://github.com/ewsdocker/debian-firefox/wiki/QuickStart#timestamps)  
         * [X11 Server](https://github.com/ewsdocker/debian-firefox/wiki/QuickStart#x11-server)  
         * [UIDs and GIDs](https://github.com/ewsdocker/debian-firefox/wiki/QuickStart##uids-and-gids)  
            * [About user namespaces](https://github.com/ewsdocker/debian-firefox/wiki/QuickStart#about-user-namespaces) 
            * [Running outside user namespaces](https://github.com/ewsdocker/debian-firefox/wiki/QuickStart#running-outside-user-namespaces)
            * [Specifying UID and GID](https://github.com/ewsdocker/debian-firefox/wiki/QuickStart#specifying-uid-and-gid)  


   * [Quick Start - 9.5.0](https://github.com/ewsdocker/debian-firefox/wiki/QuickStart-Versioned)
      * [Installing debian-firefox 9.5.0](https://github.com/ewsdocker/debian-firefox/wiki/QuickStart-Versioned#installing-debian-firefox)
         * [Usage](https://github.com/ewsdocker/debian-firefox/wiki/QuickStart-Versioned#usage)
         * [Environment Variables](https://github.com/ewsdocker/debian-firefox/wiki/QuickStart-Versioned#environment-variables)
         * [Data Volumes](https://github.com/ewsdocker/debian-firefox/wiki/QuickStart-Versioned#data-volumes)
      * [Running debian-firefox 9.5.0](https://github.com/ewsdocker/debian-firefox/wiki/QuickStart-Versioned#running-debian-firefox)
         * [Mapping run-time resources](https://github.com/ewsdocker/debian-firefox/wiki/QuickStart-Versioned#mapping-run-time-resources)  
            * [Mapping Data Volumes](https://github.com/ewsdocker/debian-firefox/wiki/QuickStart-Versioned#mapping-data-volumes)  
         * [Persistence](https://github.com/ewsdocker/debian-firefox/wiki/QuickStart-Versioned#persistence)
         * [Timestamps](https://github.com/ewsdocker/debian-firefox/wiki/QuickStart-Versioned#timestamps)  
         * [X11 Server](https://github.com/ewsdocker/debian-firefox/wiki/QuickStart-Versioned#x11-server)  
         * [UIDs and GIDs](https://github.com/ewsdocker/debian-firefox/wiki/QuickStart-Versioned##uids-and-gids)  
            * [About user namespaces](https://github.com/ewsdocker/debian-firefox/wiki/QuickStart-Versioned#about-user-namespaces) 
            * [Running outside user namespaces](https://github.com/ewsdocker/debian-firefox/wiki/QuickStart-Versioned#running-outside-user-namespaces)
            * [Specifying UID and GID](https://github.com/ewsdocker/debian-firefox/wiki/QuickStart-Versioned#specifying-uid-and-gid)  


   * [Command-line Interface](https://github.com/ewsdocker/debian-firefox/wiki/CommandLineInterface)
      * [Persisting Container Modifications](https://github.com/ewsdocker/debian-firefox/wiki/CommandLineInterface#persisting-container-modifications)  


   * [Docker Tags](https://github.com/ewsdocker/debian-firefox/wiki/DockerTags)  
      * [Docker Tag History](https://github.com/ewsdocker/debian-firefox/wiki/DockerTags#docker-tag-history)
   

   * [License](https://github.com/ewsdocker/debian-firefox/wiki/License)

#### Newest Version  

<table>
  <thead>
    <tr>
      <th>&nbsp;Docker Tag&nbsp;</th>
      <th>&nbsp;Git Version&nbsp;</th>
      <th>&nbsp;Firefox Version&nbsp;</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th colspan=3><br>Newest Version<br><br></th>
    </tr>
    <tr>
      <th><b>latest</b></th>
      <th>9.5.0</th>
      <th>60.3.0</th>
    </tr>
    <tr>
      <th><b>9.5.0</b></th>
      <th>9.5.0</th>
      <th>60.3.0</th>
    </tr>
    <tr>
      <th colspan=3><br>Edge<br><br></th>
    </tr>
    <tr>
      <th><b>edge</b></th>
      <th>9.5.0</th>
      <th>60.3.0</th>
    </tr>
  </tbody>
</table>  

### Overview  

**ewsdocker/debian-firefox** is built upon [ewsdocker/debian-openjre](https://github.com/ewsdocker/debian-openjre/wiki), which is built upon [ewsdocker/debian-base-gui](https://github.com/ewsdocker/debian-base-gui/wiki), and provides the current Firefox in a Docker image.  
