Welcome to the Pinnacle-tar-DICOM wiki!

### Bug reporting and issues

Users should post bug reports and issues on the [issues tab](https://github.com/AndrewWAlexander/Pinnacle-tar-DICOM/issues).

### Guide 
1. Python is required to run this script

     1. There are many guides online for python beginers
     1. A number of python libraries are required to run the code such as (dicom, & numpy)
1. Unzip a pinnacle tar file
1. Configure the script

      1. Global Variable update

            1. Inputf: This path points to the location of the tar file Mount_0 directory  
            1. outputfolder: This path points to the location of where the user wants to store the DICOM files on their platform
            1. PDDxMV: This variable defines the output in cGy/MU for x MV energy. This absolute conversion is needed if to determine the MUs per beam.   

1. Runscript

   1. Execute ./createDICOM(Patient_folder_name), where Patient_folder_name is the folder within the Mount_0 directory that you want to convert to DICOM files. 


