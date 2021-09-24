<!-- Output copied to clipboard! -->


<p style="color: red; font-weight: bold">>>>>>  gd2md-html alert:  ERRORs: 0; WARNINGs: 0; ALERTS: 5.</p>
<ul style="color: red; font-weight: bold"><li>See top comment block for details on ERRORs and WARNINGs. <li>In the converted Markdown or HTML, search for inline alerts that start with >>>>>  gd2md-html alert:  for specific instances that need correction.</ul>

<p style="color: red; font-weight: bold">Links to alert messages:</p><a href="#gdcalert1">alert1</a>
<a href="#gdcalert2">alert2</a>
<a href="#gdcalert3">alert3</a>
<a href="#gdcalert4">alert4</a>
<a href="#gdcalert5">alert5</a>

<p style="color: red; font-weight: bold">>>>>> PLEASE check and correct alert issues and delete this message and the inline alerts.<hr></p>



# Premiers pas avec le Nucleo-64 STM32L476RG


[TOC]



# Premier pas {#premier-pas}


## Instructions d’installation {#instructions-d’installation}

Voici les instructions pour démarrer la programmation avec le module NUCLEO STM32L476RG.

Toutes les instructions de base se retrouvent dans cette [page](https://wiki.st.com/stm32mcu/wiki/STM32StepByStep:Step1_Tools_installation#Install_STM32CubeMX).

Voici un résumé:



1. Téléchargez et installez les outils suivants:
    a. [STM32CubeMX](https://www.st.com/en/development-tools/stm32cubeide.html#get-software) : Il s’agit du configurateur graphique pour le microcontrôleur (MCU).
    b. [STM32CubeIDE](https://www.st.com/en/development-tools/stm32cubeide.html#get-software) : Il s’agit de l’environnement de développement (IDE) basé sur Eclipse
    c. [STM32CubeProg](https://www.st.com/content/st_com/en/products/development-tools/software-development-tools/stm32-software-development-tools/stm32-programmers/stm32cubeprog.html#get-software) : Il s’agit du logiciel pour téléverser le code compilé sur le MCU.
2. Installation du firmware STM32
    a. Exécutez STM32CubeMX
    b. Dans le menu “Help”, cliquez sur “_Manage embedded software packages_” \


<p id="gdcalert1" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image1.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert2">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text]("https://raw.githubusercontent.com/nbourre/nbourre.github.io/master/images/javaw_HQhtukrICs.png" "image_tooltip")

    6. Dans la liste, recherchez pour STM32L4
    7. Sélectionnez la dernière version de “_STM32Cube MCU Package for STM32L4 series_” \


<p id="gdcalert2" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image2.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert3">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image2.png "image_tooltip")

    8. Cliquez sur “Install now”
        1. Cela peut prendre quelques minutes, car il doit télécharger des fichiers volumineux.
    9. Une fois ces étapes terminées, les librairies et les exemples devraient être dans le dossier “%userprofile%\STM32Cube\Repository\STM32Cube_FW_L4_V1.17.0”
        2. **Note :** Au moment d’écrire ces lignes, j’utilisais la version 1.17.0. Les chiffres varient selon la version téléchargée.


## Premier téléversement {#premier-téléversement}

Voici les instructions pour téléverser notre premier code.



1. Démarrez STM32CubeIDE
2. S’il le demande, sélectionnez un dossier pour mettre vos projets.
    1. Ce dossier est le "workspace”
3. Dans le menu “File”, sélectionnez “Open project from file system...”
4. Dans la fenêtre cliquez sur “Directory…”
5. Récupérez le dossier “_%userprofile\STM32Cube\Repository\STM32Cube_FW_L4_Vx.xx.x\Projects\NUCLEOL476RG\Examples_LL\GPIO\GPIO_InfiniteLedToggling”_
6. Sélectionnez le projet “**_GPIO_InfiniteLedToggling\SW4STM32\STM32L476RG_NUCLEO_**”
7. Acceptez le popup qui demande la conversion. \


<p id="gdcalert3" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image3.gif). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert4">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image3.gif "image_tooltip")

8. Les paramètres par défaut sont corrects pour ce didacticiel.
9. Dans le volet “Project Explorer”, ouvrez le fichier “STM32L476RG_NUCLEO/Exemple/User/main.c”
10. Cliquez sur le bouton **_Debug_**
    2. 

<p id="gdcalert4" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image4.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert5">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image4.png "image_tooltip")

11. Assurez-vous que le NUCLEO est branché dans un port USB de l’ordinateur.
12. Dans l’onglet “Debugger”, cochez “Shared ST_LINK” \


<p id="gdcalert5" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image5.gif). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert6">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image5.gif "image_tooltip")

13. Cliquez sur “Ok”
14. Si tout se passe comme prévu, vous avez maintenant envoyé du code sur le Nucleo

Explorer le fonctionnement du code.


## Explication du code principale

Voici le code pour le projet “GPIO_InfiniteLedToggling”


```
int main(void)
{
  /* Configure the system clock to 80 MHz */
  SystemClock_Config();
 
  /* -2- Configure IO in output push-pull mode to drive external LED */
  Configure_GPIO();

  /* Toggle IO in an infinite loop */
  while (1)
  {
	LL_GPIO_TogglePin(LED2_GPIO_PORT, LED2_PIN);
    
	/* Insert delay 250 ms */
	LL_mDelay(250);
  }
}
```

