SAS functions for Git
GITFN_CLONE 	Clones a Git repository (for example, from GitHub) into a directory on the SAS server.
GITFN_COMMIT 	Commits staged files to the local repository
GITFN_DIFF	Returns the number of diffs between two commits in the local repository and creates a diff record object for the local repository.
GITFN_PUSH 	Pushes the committed files in the local repository to the remote repository.
GITFN_NEW_BRANCH 	Creates a Git branch
Here's an example program that clones (that is, copies into a local space) a repository that contains code samples 


* `data _null_;
*  version = gitfn_version();
*  put version=;             
*  
*  rc = gitfn_clone("https://github.com/sascommunities/sas-dummy-blog/",
*    "c:\Projects\sas-dummy-blog");
*  put rc=;
* run;`