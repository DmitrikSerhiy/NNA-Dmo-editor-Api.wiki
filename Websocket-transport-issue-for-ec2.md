By default windows server 2016 on ec2 instance does not have websocket protokol installed.
For each new instance which requires tcp comunication via websocket protocol install it manually using following command:

`Add-WindowsFeature Web-WebSockets`

Then error: "None of the transports supported by the client are supported by the server" should be gone.

Use `Get-WindowsFeature | Where-Object {$_. installstate -eq "installed"} | Format-List Name,Installstate | more` command to check whether protocol is installed
