<h2 align="center">Objective: To describe the process for accessing the teams Solidworks files.</h>

# Contents
  - [Pre-Requisites](#pre)
  - [Introduction](#intro)
  - [Setup](#setup)
  - [Using Solidworks PDM](#using)

***
## <a name="pre">Pre-Requisites</a>
1. Be an active member of the team and **have completed the roster form**.
2. **Have the most recent release of Solidworks installed**, most recent release can be found on the [Network Software](https://onecampus.vt.edu/launch-task/all/network-software) page. Instructions on how to [install Solidworks](https://github.com/VTAstrobotics/Documentation/wiki/Installing-Solidworks).
3. **Have the VT VPN installed** (**always needed for access now**). Instructions on installing the VPN can be found [here](https://vt4help.service-now.com/sp?id=kb_article&sysparm_article=KB0010740&sys_kb_id=830ddaf647646690b7f0f600436d431b&spa=1)

**Important: You need to be using the VPN to set-up and access the server at all times! Even if you are on campus!**

**Note: You must use the "VT Traffic" when logging into the VPN. Using "All Traffic" WILL NOT allow you to log in**

***
## <a name="intro">Introduction</a>

The team is using Solidworks PDM as the storage solution for our CAD files. Solidworks PDM integrates with the native file explorer and task pane inside Solidworks to allow users to access files off a shared network drive. It adds functionality like revision control, check in and out functions and much more.

***
## <a name="setup">Solidworks Install</a>

1. Have all the pre-requisites completed.

2. Follow the following instructions on how to install Solidworks PDM from [GoEngineer](https://www.goengineer.com/blog/solidworks-pdm-client-installation-existing-solidworks-installation). Below it the relevant info to help you follow along with the GoEngineer Guide. 

3. "Select your PDM Product"

* `SOLIDWORKS PDM Professional`

4. "Select your PDM Client Type"

* `SOLIDWORKS PDM CAD Editor`

5. "Select your Add-ins"

* `Make sure Solidworks Add-In is selected`

<img src="https://cdn.goengineer.com/solidworks-pdm-client-options-summary.jpg?format=webp" width="700">

***

> Note: Any issues with the installation of Solidworks or the addition of the PDM to your installation can be directed to the SWAT office. Email [coelabsupport@vt.edu](mailto:coelabsupport@vt.edu) or make a ticket on the swat website to request support: [https://canvas.vt.edu/courses/35699/discussion_topics/2232010](https://nam04.safelinks.protection.outlook.com/?url=https%3A%2F%2Fcanvas.vt.edu%2Fcourses%2F35699%2Fdiscussion_topics%2F2232010&data=05%7C02%7Canthonydelcoro%40vt.edu%7C18e132f4eddd4c57ad0d08de1584cbd2%7C6095688410ad40fa863d4f32c1e3a37a%7C0%7C0%7C638971857254740471%7CUnknown%7CTWFpbGZsb3d8eyJFbXB0eU1hcGkiOnRydWUsIlYiOiIwLjAuMDAwMCIsIlAiOiJXaW4zMiIsIkFOIjoiTWFpbCIsIldUIjoyfQ%3D%3D%7C0%7C%7C%7C&sdata=vf0CT0BzZ%2F2BbESZ08tJ0jh7Rkz7nXODNFqoOWjJGQg%3D&reserved=0)

> Additionally, Virginia Tech has other resources. You can browse the knowledge base [here](https://4help.vt.edu/sp).

***
## View Setup

> Note: Any issues beyond this point can be directed to our team members. Please reach out in #general-mechteam or any relevant lead.

**You need to have been added to the PDM manually before continuing the process. You will not be able to log-in if your credentials have not been added. Please contact your sub team lead if you don't know if you've been added.**

6. "Server Name"

* `198.82.152.221 (if that doesn't work, try astro.ware.coe.vt.edu)`

7. "Server Port"

* `Default (3030)`

**If you are getting "Could not connect to Archive Server" please make sure you are connected to the VPN, even if you are on campus.**

<img src="https://cdn.goengineer.com/create-solidworks-pdm-vault-view.png?format=webp" width="700">

***

### Deviation from GoEngineer:

You will now be prompted to log in. You will use the same credentials as your regular VT log in (used for Canvas, Microsoft, HokieSPA, ect.) It will be your PID (typically the first part of your email) and your regular password.

**Important: You will need to change the domain from your local IP address to "HOKIES". Select the domain bock (highlighted in red) and use backspace to clear your local IP address.**

You should then be able to continue the install process as shown on the website.

<img src="https://i.imgur.com/Q1335i6.png" width="700">

***

8.  "Connect to ASTROVAULT"
* `It should be the only one available, click the checkbox on the left hand side.`

<img src="https://cdn.goengineer.com/vault-connect-solidworks-pdm.png?format=webp" width="700">

***

9.  "File Location"
* `This is where files you modified will be cached before getting sent to the server. You can leave it blank and it will create a folder at the highest level of your C Drive. If you choose to use another file location, make sure it is at a high level to avoid exceeding the Windows path character limit.`

10. "Attach Type"
* `Doesn't matter which one you choose.`

<img src="https://cdn.goengineer.com/solidworks-pdm-vault-connection.png?format=webp" width="700">

***

**You have now successfully installed the PDM viewer. The vault should be pinned to the quick access on the file explorer.**

***

## <a name="using">Using Solidworks PDM</a>

To familiarize yourself with the interface, reference the following resources.
- Solidworks Guide: already on your computer, simply copy and past the file path into the windows search bar.
    * `C:\Program Files\SOLIDWORKS Corp 2025\SOLIDWORKS PDM\Lang\GB\Getting_Started`
- Basic user interface instructions from [Cati](https://www.cati.com/blog/beginners-guide-to-using-solidworks-pdm/)
- If you find more resources please add them, this is our first year using this. So we are all learning as we go.

***
### Specific to Astrobotics

The share point is divided into folders
- Each subsystem (01, 02, 03, 04) have their own folder. This is dedicated to the current most progressed model of their subsystem. 
- Any additional resources are stored in the "Additional Resources" folder.
  - This includes last year's robot and projects specific to the bay.
- The last folder is called "Workspaces". This is where any work you are developing will live.

**To start, open the "Workspaces" folder and create a new folder with your first and last name as the title: "Joe Doe"**
***
**Important:** If you are making an assembly, all files in the assembly must be present in the server. You can not create any external reference to files on your local machine.
***

**Whenever you are working on files outside of your workspace, you must check out the file.**
- This will put the file in a "read only" state for everyone else and ensure that no one else is trying to edit the file you.
- It also allows revisions of files to be saved and restored. 
- When a part is checked back in, it will create a revision of the part and store the previous revision under the version history.

