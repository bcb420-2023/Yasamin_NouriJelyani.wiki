<b>Issues:</b> 
* Cannot find the rstudio directory, so the -v tag from the instructions does not work

<b>Instructions:</b>
<ol>
  <li>Open Powershell</li>
  <li>put in command:</li>
 <i>> docker images</i> <br>
to get the images that are I have, and copy the risserlin/bcb420-base-image
  <li>Then, in the working directory of interest, where you want to put the pointer, and save the files run the command</li>
<i>> docker run -e PASSWORD=changeit -v ${pwd}:/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2023
</i> <br>


 <li>Then go to browser and type in search bar:</li>
localhost:8787 <br>
<li>username:rstudio <br> pass:changeit</li>


</ol> 

