---
title: Access to server
order: 2
showPolicies: false
---
# Using the DDL server

We assembled a guide meant for lab members of the DDL who will be making use of our in-lab server. You can access the server using the information in our [GitHub repository](https://github.com/datadiversitylab/ddl_server).

Originally written by Hector D. Garcia-V. (Lab Manager). Last updated by Cristian Roman in December 2026.

## Before you start

You'll need three things:

* Access to the [ddl_server repository](https://github.com/datadiversitylab/ddl_server). It's private, so ask Cristian to add you.
* The lab password. It's in the lab's password manager. If it hasn't been shared with you, reach out to Cristian.
* A connection to the university network. If you're off campus, connect to the [University of Arizona VPN first](https://vpn.arizona.edu/). If you have trouble setting it up, contact Cristian.

For simplicity, the server has one shared account for everyone. Work only inside your own folder under Documents (with your name). Check with the lab before running long jobs. Please keep the server clean and organized.

## Connecting to the server

The [repository](https://github.com/datadiversitylab/ddl_server) has a file for Windows and a file for Mac or Linux. Download the one for your computer and double-click it (or `chmod +x ddl_server_mac.command` in Mac). A short menu lets you choose between the terminal, RStudio or Jupyter. Note that the repository also explains what to do the first time you open the file, and how to connect manually if the file doesn't work.

## Using RStudio Server

RStudio runs on the server and opens in your web browser. You don't need RStudio installed on your computer.

1. Open the connection file and choose RStudio.
2. Enter the lab password. The window will look stuck. That's expected. Leave it open while you work.
3. Your browser opens `http://localhost:8787`. Refresh the page after you enter the password.
4. Log in to RStudio with the lab account and password.
5. When you finish, close the browser tab and the connection window.

Your R session stays open on the server, so you can pick up where you left off. Everyone shares this session, so don't leave long analyses running in the console. Use Source as Background Job in RStudio, or run your script with Rscript inside tmux (see below).

## Using Jupyter

Jupyter also runs on the server and opens in your browser.

1. Open the connection file and choose Jupyter.
2. Enter the lab password and leave the window open.
3. Your browser opens `http://localhost:8888`. Refresh the page after you enter the password.
4. Enter the Jupyter password.
5. When you finish, close the browser tab and the connection window.

Each notebook runs on its own, but two people editing the same notebook can overwrite each other's work.

## Using Git on the server

The server is already connected to GitHub through a lab account. You don't need to log in, create a token, or set up SSH keys. All commits made on the server are saved under this account, so add your name to every commit message.

Working in RStudio:

1. Go to File > New Project > Version Control > Git.
2. Paste the repository URL from GitHub (green Code button). HTTPS or SSH both work.
3. Save the project inside your own folder.
4. Open the project. The Git tab appears next to Environment.
5. Click Pull before you start working.
6. When you're ready to save changes, check the files you want to include and click Commit.
7. Write a short message and add your name at the end, for example: `Add phylogeny plots`.
8. Click Push to send your changes to GitHub.

Working in the terminal:

```bash
git pull
git add file.R
git commit -m "Add phylogeny plots"
git push
```

Always pull before you start. Don't commit large data files or results (>100 mb), and don't change the Git settings on the server.

## Keeping jobs running with tmux

If you close your terminal or lose your connection, anything running in your SSH session stops. Note that this is not the case for Rstudio server or Jupyter notebooks. tmux prevents this from happening in the ssh session by keeping a given session alive on the server.

* Start a named session: `tmux new -s analysis`
* Run your work inside it.
* To leave without stopping anything, press `Ctrl+b`, release, then press `d`. This is called detaching. You can now close the terminal or log out.
* Log back in and reattach: `tmux attach -t analysis`
* To see your open sessions: `tmux ls`
* When the job is done, type `exit` inside the session to close it.

Use one session per project and give it a name you'll remember. Everyone shares one account, so everyone can see every session. Only close your own.

## Running R scripts with Rscript

Rscript runs an R script from the command line. It starts R, runs the whole file, and closes R when it's done. We use it because an interactive R session needs you to be there. A script doesn't. Start it inside tmux, detach, and come back when it's finished.

* Run a script: `Rscript my_script.R`
* Keep a record of what the script printed: `Rscript my_script.R > my_script.log 2>&1`
* Check progress by reattaching to your tmux session or by reading the log: `tail my_script.log`

Nothing will be on your screen when you come back, so have the script save its results with `saveRDS()` or `write.csv()`. Test your script on a small subset first. Then run the full analysis.

## Running Python scripts

Python runs a script from the command line the same way Rscript does. It runs the whole file and closes when it's done. Start it inside tmux, detach, and come back when it's finished.

* Run a script: `python3 my_script.py`
* Keep a record of what the script printed: `python3 -u my_script.py > my_script.log 2>&1`
* Follow the log live: `tail -f my_script.log`. Press `Ctrl+c` to stop watching. The script keeps running.

The `-u` flag matters. Without it, Python holds its output in a buffer, so the log can stay empty for a long time even when the script is running fine.

Have the script save its results, with `to_csv()` for tables or `pickle` for other objects. If your script needs extra packages, create a virtual environment once with `python3 -m venv env`. Activate it each time with `source env/bin/activate`, then install what you need with `pip install package_name`.

Test your script on a small subset first. Then run the full analysis.
