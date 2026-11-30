Verify the JMeter application inside your Docker image:
Run this command in /mnt/d/Workspace/jmeter to confirm the JMeter application responds inside the container:

Bash
docker compose run --rm jmeter --version
Verification: The terminal displays the Apache JMeter ASCII banner and version 5.6.3.

Open your workspace in VS Code:

Bash
code .
Verification: VS Code opens D:\Workspace\Jmeter connected to WSL: Ubuntu. Your local folders on D:\Workspace\Jmeter map directly into the container:

D:\Workspace\Jmeter\tests → Put your .jmx test scripts here.

D:\Workspace\Jmeter\results → View your .jtl logs and HTML dashboard reports here.

D:\Workspace\Jmeter\data → Put CSV test data files here.

How to launch the JMeter GUI (if you want the visual window to build/record scripts):

Option A (Launch GUI directly from your Docker container onto Windows via WSLg):

Bash
docker compose run --rm -e DISPLAY=$DISPLAY -v /tmp/.X11-unix:/tmp/.X11-unix --entrypoint /opt/jmeter/bin/jmeter jmeter
Verification: The graphical Apache JMeter window opens directly on your Windows desktop, and saving a test plan to /jmeter/tests/ saves it straight to D:\Workspace\Jmeter\tests\.

Option B (Windows Native GUI + Docker Execution): Download Apache JMeter locally on Windows solely to design .jmx files visually, save them into D:\Workspace\Jmeter\tests, and run load tests via docker compose up.
