## General

* In order to run the whole FastSurfer pipeline you need to have a FreeSurfer License.


## Local

## Docker 

## Singularity

* __Set up Singularity__
	
	#### Generate a acces token

     1. Go to: https://cloud.sylabs.io/
     2. Click “Sign In” and follow the sign in steps.
     3. Click on your login id (same and updated button as the Sign in one).
     4. Select “Access Tokens” from the drop down menu.
     5. Enter a name for your new access token, such as “test token”
     6. Click the “Create a New Access Token” button.
     7. Click “Copy token to Clipboard” from the “New API Token” page.
     8. Run singularity remote login and paste the access token at the prompt.

	For more in information see https://sylabs.io/guides/3.6/user-guide/ 
	
* __Build singularity images__:
  In order to build Singularity images locally you need to be root. 
  But there is a workaround see [Singularity](https://github.com/VellaRo/FastSurfer/wiki/Singulaity/) [TODO]

## Frequent Problems:

* __General__:

    * __license not found__ 
	
	   ERROR: FreeSurfer license file /opt/freesurfer/license.txt not found.

	   you did not export the license:

	   Answer:
	   ```
	   export FS_LICENSE=/pathToLicense/.license
	   ```
   * __wrong directory__ 
	
	   ERROR: no such file or directory
 
	   you might be in the wrong directory

	   Answer: build in: ../FastSurfer/Singularity | ../FastSurfer/Docker
		   run in: ../FastSurfer
		
	

* __Singularity__:
		
    * __token expired__ 
	   
          FATAL: 
          While performing build: failed to post request to remote build service: Failed to verify auth token in request: token is expired (401 Unauthorized)
	   
	   the token expired:
	   
	   Answer: create an new Token (see Set up Singularity in FAQ)

    * __remote builder storage is full__
	
	   FATAL: Unable to push image to library: request did not succeed: quota error: storage quota exceeded (507 Insufficient Storage)
	
	   You do not have suficcient space on the remote server.
	 
	   Answer: eliminate images on https://cloud.sylabs.io/library/USER , and build again



