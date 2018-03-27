# mft-sample-application-golang
# This is a sample application, which gets the default attributes from MFT REST service.
**How to use it ?**
1) install golanguage
   _https://golang.org/doc/install_
2) set the environment variable "GOPATH" till the application is downloaded.
eg.)
   _ set GOPATH=C:\Users\IBM_ADMIN\goWorkspace_
3) build the application 
  >_go build mftRESTsampleApplication.go_
  The above command will generate an executable by name **mftRESTsampleApplication.exe**
4) All set to work with the sample application in go.


**Options:**
The above executable will accepts hostName, portNumber and the serviceName (agent/transfer) as input arguments.

Example:
1.) Execute the command with default value
          _mftRESTsampleApplication.exe_
2.) Execute the command by passing values
   _mftRESTsampleApplication.exe  -host 9.23.34.45 -port 8989 -service transfer_
3.) Execute the command by passing just required values
   _mftRESTsampleApplication.exe -service transfer_
