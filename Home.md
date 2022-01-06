<HEAD>

<META content="text/html; charset=utf-8" http-equiv=Content-Type>
<LINK HREF="IBEHTMLDoc.css" type=text/css rel=STYLESHEET>
 

 
</HEAD>
<div id="top"></div>
<!--
*** Thanks for checking out the Best-README-Template. If you have a suggestion
*** that would make this better, please fork the repo and create a pull request
*** or simply open an issue with the tag "enhancement".
*** Don't forget to give the project a star!
*** Thanks again! Now go create something AMAZING! :D
-->



<!-- PROJECT SHIELDS -->
<!--
*** I'm using markdown "reference style" links for readability.
*** Reference links are enclosed in brackets [ ] instead of parentheses ( ).
*** See the bottom of this document for the declaration of the reference variables
*** for contributors-url, forks-url, etc. This is an optional, concise syntax you may use.
*** https://www.markdownguide.org/basic-syntax/#reference-style-links
-->




<!-- PROJECT LOGO -->
<div align="center">
  <a href="https://github.com/MaximTelyatnick/TechnicalProcessControlg">
    <img src="Screenshots/TPC.png" alt="Logo" width="80" height="80">
  </a>

<h3 align="center">TechnicalProcessControl</h3>
<br/>
  <p align="center">
    The program allows you to simplify the process of creating technical processes.
    </p>
  <div align="center">

   [About The Project](#about-the-project) •
   <a href="https://www.youtube.com/watch?v=hffeZHG6lZE">View Demo •</a>
   [Installation](#installation) •
   [Configuration](#configuration) •
   
   </div>
 </div>

  


<!-- ABOUT THE PROJECT -->
## About The Project
<p align="left">The main application form includes the structural number of the product, the drawing of the part, the technical process of creating the product, the materials spent on manufacturing. Using the buttons "Add", "Edit", "Delete", the user can edit the structure element, which consists of the drawing number, the number of blanks, physical parameters of the product, and the type of material.</p>
 <br />
<a href="https://github.com/MaximTelyatnick/TechnicalProcessControl">
    <img src="https://github.com/MaximTelyatnick/TechnicalProcessControl/Screenshots/MainForm.jpg" alt="Main window" width="1000" height="480">
  </a>
  <h4 align="center">Main Form Structure</h4>
The program supports five types of technical processes.
  The structure editing form allows you to specify the parent links of the structural element, the parent drawing, the current drawing (or call the form for creating a drawing, editing, creating a revision), workflows (and editing operations for workflows).
</p>
  <a href="https://github.com/MaximTelyatnick/TechnicalProcessControl">
    <img src="Screenshots/StructuraEditForm.jpg" alt="Main window" width="1372" height="500">
  </a>
  <h4 align="center">Structure editing form</h4>
<p align="left">  The program supports five types of technical processes. </p>
  <div align="center">
  <a href="https://github.com/MaximTelyatnick/TechnicalProcessControlg">
    <img src="Screenshots/TechnicallProcessesType.jpg" alt="Types of technical processes" width="1000" height="400">
  </a>
  <h4 align="center">Types of technical processes</h4>
 </div>
  
  
  
  The form for editing the technical process allows you to specify the size of the drawing of the product, revision of the technical process, parameters of the workpiece, date of creation of the technical process, consumables. A universal template of the .xls format has been developed to simplify the creation of technical processes; it is also possible to use a ready-made technical process (automatic change of parameters within the technical process file does not work in this case).

<div align="center">
  <a href="https://github.com/MaximTelyatnick/TechnicalProcessControlg">
    <img src="Screenshots/EditTechnicalProcess.jpg" alt="Process editing form" width="541" height="437">
  </a>
  <h4 align="center">Process editing form</h4>
 </div>
 The program contains the following bases: base of drawings, base of materials, base of product details, base of scanned drawings, base of operations.
<div align="center">
  <a href="https://github.com/MaximTelyatnick/TechnicalProcessControlg">
    <img src="Screenshots/BasesMenu.jpg" alt="Bases menu" width="1000" height="400">
  </a>
  <h4 align="center">Bases menu</h4>
 </div>






### Built With

* [Entity Framework](https://docs.microsoft.com/en-us/ef/?ranMID=46131&ranEAID=a1LgFw09t88&ranSiteID=a1LgFw09t88-hlluP1_OXfxgOwFLJlEmrQ&epi=a1LgFw09t88-hlluP1_OXfxgOwFLJlEmrQ&irgwc=1&OCID=AID2200057_aff_7806_1243925&tduid=%28ir__69bg1pxcickf6zoxfl9yvpgsmf2xoyl6stjahgn300%29%287806%29%281243925%29%28a1LgFw09t88-hlluP1_OXfxgOwFLJlEmrQ%29%28%29&irclickid=_69bg1pxcickf6zoxfl9yvpgsmf2xoyl6stjahgn300)
* [Firebird](http://www.firebirdsql.org/)
* [Visual Studio Code](https://code.visualstudio.com/)
* [DevExpress](https://www.devexpress.com/)



## Installation
1. Clone the repo
   ```sh
   git clone https://github.com/MaximTelyatnick/TechnicalProcessControl.git
   ```
2. Build all project in solution 
3. Create database in firebird (support firebird 2.5)
