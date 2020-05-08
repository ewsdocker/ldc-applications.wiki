
__Preliminary Documentation__ - 2019-11-29
____  
__ldc-eclipse: The LDC (Linux Docker Container) Eclipse IDE project.__  

Current Development Version: __0.1.0-b1__  
Latest Release Version: __n/a__  

[Wiki](https://github.com/ewsdocker/ldc-eclipse/wiki)  
[Repository](https://github.com/ewsdocker/ldc-eclipse)  
[Docker Images](https://hub.docker.com/r/ewsdocker/ldc-eclipse)

____  

__ldc-eclipse__ leverages the power of Docker to generate Eclipse Integrated Development Environments (IDEs) for 7 development languages from a single Dockerfile.

The currently supported IDEs are:

<table border=0>
 <caption><b><u>Eclipse IDEs</u></b><br></caption>
 <thead>
  <tr>
   <th>&nbsp;Development&nbsp;<br>&nbsp;Language&nbsp;</th>
   <th>&nbsp;Image&nbsp;<br>&nbsp;Version&nbsp;</th>
   <th>&nbsp;Parent&nbsp;<br>&nbsp;(ldc-devstack)&nbsp;</th>
  </tr>
 </thead>
 <tbody>
  <tr>
   <th colspan="4"><hr></th>
  </tr>
  <!-- ------------- -->
  <!--      C++      -->
  <!-- ------------- -->
  <tr valign=top>
   <th>&nbsp;<a href="https://github.com/ewsdocker/ldc-eclipse/wiki/Cpp">C++</a>&nbsp;</th>
   <td>&nbsp;<a href="https://github.com/ewsdocker/ldc-eclipse/wiki/Cpp">dcc</a>&nbsp;</td>
   <td>&nbsp;<a href="https://github.com/ewsdocker/ldc-devstack/wiki/JDK11Gtk3Home">djdk11-gtk3</a>&nbsp;</td>
  </tr>
  <!-- ----------------- -->
  <!--      Fortran      -->
  <!-- ----------------- -->
  <tr valign=top>
   <th>&nbsp;<a href="https://github.com/ewsdocker/ldc-eclipse/wiki/Fortran">Fortran</a>&nbsp;</th>
   <td>&nbsp;<a href="https://github.com/ewsdocker/ldc-eclipse/wiki/Fortran">dfortran</a>&nbsp;</td>
   <td>&nbsp;<a href="https://github.com/ewsdocker/ldc-devstack/wiki/FORTJDK11Home">dfortran-jdk11</a>&nbsp;</td>
  </tr>
  <!-- -------------- -->
  <!--      Java      -->
  <!-- -------------- -->
  <tr valign=top>
   <th>&nbsp;<a href="https://github.com/ewsdocker/ldc-eclipse/wiki/Java">Java</a>&nbsp;</th>
   <td>&nbsp;<a href="https://github.com/ewsdocker/ldc-eclipse/wiki/Java">djdk11</a>&nbsp;</td>
   <td>&nbsp;<a href="https://github.com/ewsdocker/ldc-devstack/wiki/JDK11GTK3Home">djdk11-gtk3</a>&nbsp;</td>
  </tr>
  <!-- -------------------- -->
  <!--      JavaScript      -->
  <!-- -------------------- -->
  <tr valign=top>
   <th>&nbsp;<a href="https://github.com/ewsdocker/ldc-eclipse/wiki/Javascript">JavaScript</a>&nbsp;</th>
   <td>&nbsp;<a href="https://github.com/ewsdocker/ldc-eclipse/wiki/Javascript">djs</a>&nbsp;</td>
   <td>&nbsp;<a href="https://github.com/ewsdocker/ldc-devstack/wiki/NJS13JDK11Home">dnjs13-jdk11</a>&nbsp;</td>
  </tr>
  <!-- ------------------- -->
  <!--      Perl 5.30      -->
  <!-- ------------------- -->
  <tr valign=top>
   <th>&nbsp;<a href="https://github.com/ewsdocker/ldc-eclipse/wiki/Perl">Perl</a>&nbsp;</th>
   <td>&nbsp;<a href="https://github.com/ewsdocker/ldc-eclipse/wiki/Perl">dperl</a>&nbsp;</td>
   <td>&nbsp;<a href="https://github.com/ewsdocker/ldc-devstack/wiki/PERLJDK11Home">dperl-jdk11</a>&nbsp;</td>
  </tr>
  <!-- ----------------- -->
  <!--      Php 5.6      -->
  <!-- ----------------- -->
  <tr valign=top>
   <th>&nbsp;<a href="https://github.com/ewsdocker/ldc-eclipse/wiki/Php">Php</a>&nbsp;</th>
   <td>&nbsp;<a href="https://github.com/ewsdocker/ldc-eclipse/wiki/Php">dphp</a>&nbsp;</td>
   <td>&nbsp;<a href="https://github.com/ewsdocker/ldc-devstack/wiki/PHP56JDK11Home">dphp5.6-jdk11</a>&nbsp;</td>
  </tr>
  <!-- -------------- -->
  <!--      Qt 4      -->
  <!-- -------------- -->
  <tr valign=top>
   <th>&nbsp;<a href="https://github.com/ewsdocker/ldc-eclipse/wiki/Qt">Qt</a>&nbsp;</th>
   <td>&nbsp;<a href="https://github.com/ewsdocker/ldc-eclipse/wiki/Qt">dqt</a>&nbsp;</td>
   <td>&nbsp;<a href="https://github.com/ewsdocker/ldc-devstack/wiki/QT4JDK11Home">dqt4-jdk11</a>&nbsp;</td>
  </tr>
 </tbody>
</table>  

