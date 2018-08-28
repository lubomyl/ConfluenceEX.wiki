ConfluenceRESTClient module needs settings file on start containing:
* Full path to certificate .pfx file 

(If testing on my Confluence instance ask me for providing .pfx file)

(How to create .pfx file from certificate and private key files: [.KEY + .CRT to .PFX](https://stackoverflow.com/questions/6307886/how-to-create-pfx-file-from-certificate-and-private-key))
* Certificate secret 
* Consumer key - same as entered on Confluence links link creation
* Consumer secret - RSA encrypted private key