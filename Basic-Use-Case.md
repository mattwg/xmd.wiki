An XMD user has created a working RMD script:

* The RMD script requires certain R packages to be available.  
* The RMD script may have certain user defined parameters that control the execution of the RMD script
  * Parameters may be character, numeric, date, boolean
  * Numeric parameters may be validated 
* The RMD script will generate output html and may generate other files
* The RMD script may require execution in a specific docker container in order to execute - for example with other dependencies installed

The XMD user wishes to deploy the RMD script so that other users can execute the RMD script from a simple web form.  The XMD user does this from R with the xmdDeploy() function.  This function returns a URL of the form for executing the RMD script.

Once the script is deployed the XMD user can execute the script from R using the xmdRun() command.  Output will be generated in the current working directory of the XMD user when using xmdRun().

If another user executes the script from the web form they will be able view the output html and any other files generated.  Output can be publicly available for all users to see, or secured behind a login page.

When a script is scheduled to run the users receive an email confirming the job has been scheduled to run -including a URL to browse a progress page.  If the job fails the user is notified along with any error messages.  When the job has completed the users get notification that the job has completed and a URL to view the final output.

If the script requires execution in a specific docker container then the container will be created on the fly, the job will be executed in the container, and the 



