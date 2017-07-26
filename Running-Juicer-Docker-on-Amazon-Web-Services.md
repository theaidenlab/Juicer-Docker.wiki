# Launching an Instance #

You'll first need to create an account with <a href="https://aws.amazon.com/">Amazon Web Services</a>.<br><br>

Log in to your acount by clicking on the <strong>Sign in to the AWS Console</strong> button.<br>
Click on <strong>EC2 - Virtual Servers in the Cloud</strong>.<br><br>
<center><img width="70%" src="images/ec2.jpeg"/></center><br><br>
Click the <strong>Launch Instance</strong> button.
<center><img width="70%" src="images/instance.jpeg"/></center><br><br>
Click the <strong>Community AMIs</strong> link and under <strong>Operating system</strong> select an Amazon Linux. Then press the <strong>Select</strong> button for one of the AMIs (e.g. ami-a4c7edb2).<br><br>
<center><img width="70%" src="images/comm_ami.jpeg"/></center><br><br>
You'll now need to choose an instance type. We recommend an instance with at least 8 vCPUs. Processing times will depend on the number of vCPUs and amount of memory. At minimum, we suggest the <strong>m3.2xlarge</strong>, though any instance with 8+ vCPUs will be fine. A GPU node (e.g. <strong>g2.8xlarge</strong>) is required for loop calling (HiCCUPS). To save costs, we suggest running the majority of juicer, including the building of a .hic file and Arrowhead, using a CPU instance (e.g. <strong>c3.8xlarge</strong>) and running just HiCCUPS loop calling on a GPU instance.<br><br>
<code>Disclaimer: Running EC2 has a cost by the hour - as long as the instance is running, you will be charged. Please make sure you understand <a href="http://aws.amazon.com/ec2/pricing/">Amazon's pricing policies</a> before you start working with AWS.</code><br><br>
Click <strong>Next: Configure Instance Details</strong> to continue.<br><br>
<center><img width="70%" src="images/instance_type.jpeg"/></center><br><br>
You now have the option to configure the instance. The defaults here are fine. Continue by clicking <strong>Next: Add Storage</strong>.<br><br>
<center><img width="70%" src="images/config_instance.jpeg"/></center><br><br>
Change the Root volume size to 20Gb and click <strong>Add New Volume</strong>. The size of the new volume would depend on the size of your library. As a general guide, 1B PE reads will require about 5TB of storage.  Continue by clicking <strong>Next: Add Tags</strong>.<br><br>
<center><img width="70%" src="images/storage.jpeg"/></center><br><br>
Name your instance (e.g. "Juicer_AWS").  Continue by clicking <strong>Next: Configure Security Group</strong>.<br><br>
<center><img width="70%" src="images/tag.jpeg"/></center><br><br>
The default security rules are fine for now (although you can/should edit them later).  Continue by clicking <strong>Review and Launch</strong>.<br><br>
<center><img width="70%" src="images/security.jpeg"/></center><br><br>
Review the settings, then click <strong>Launch</strong>.<br><br>
<center><img width="70%" src="images/launch.jpeg"/></center><br><br>
Now you'll need to create a new key (e.g. "juicer_aws"). Download the key pair, and it should save the file to your <strong>Downloads</strong> folder. If the file is saved as a <em>.pem.txt</em> file, you can remove the <em>.txt</em> extension to make it a <em>.pem</em> file.<br><br>
<code>This file will act as a password of sorts, and should be saved in a secure location on your computer.</code><br><br>
<center><img width="70%" src="images/key.jpeg"/></center><br><br>
You should now click <strong>Launch Instances</strong> and see something like this:<br><br>
<center><img width="70%" src="images/launched.jpeg"/></center><br><br>
Click <strong>View Instances</strong> to see details regarding your new instance.<br><br>
<center><img width="70%" src="images/new_instance.jpeg"/></center>

# Connecting to the Instance #
AWS has <a href="http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AccessingInstances.html">detailed instructions</a> for how to connect to your instance. We will briefly summarize them below.<br>
<code>Note: get the public IP address from the <strong>View Instances</strong> page (50.16.4.165 in the example here).</code><br><br>

## UNIX (OS X/Linux) ##
Open Terminal and go to the folder containing the private key (.pem file).
```
cd /path/to/folder
```
Update the permissions for the private key.
```
chmod 600 juicer_aws.pem
```
Connect with the AWS instance (ssh via public IP).
```
ssh -i juicer_aws.pem ec2-user@50.16.4.165
```

## Windows ##
Source: <a href="http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/putty.html">AWS Instructions</a><br><br>
Download <a href="http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html">PuTTY and PuTTYgen</a>. Run PuTTYgen. Under <strong>Load an existing private key file</strong>, select the existing .pem file that was created above (e.g. <strong>juicer_aws.pem</strong>). **_Do not_** select "Generate a public/private key pair". A pop-up will appear saying you have imported a key. You'll then have the option to <strong>Save private key</strong>. Save it without a passphrase as <strong>juicer_aws.ppk</strong>.<br>
Launch PuTTY. Expand the tabs under <strong>Connection>SSH>Auth</strong>. On the <strong>Auth</strong> page, there's an option to browse/load a private key file for authentication. Load the <strong>juicer_aws.ppk</strong> file here. Then go to the main session page. Use <strong>ubuntu@&lt;public_ip></strong> as the host name. Select <strong>Open</strong>.

# Setting up Docker
Source: <a href="http://docs.aws.amazon.com/AmazonECS/latest/developerguide/docker-basics.html">Amazon Web Services Documentation - Docker Basics</a>. 
After you connect to your instance, you can set up Docker on your instance based on the following instructions:<br>
1. Update the installed packages and package cache on your instance: <code>sudo yum update -y</code><br>
2. Install the most recent Docker Community Edition package: <code>sudo yum install -y docker</code><br>
3. Start the Docker service: <code>sudo service docker start</code><br>

# Mount Volume
You might need to mount the volume you created with the instance. Check with <code>df -h</code>. If your volume is already mounted, cd to that directory; else, mount the directory with the following instructions:<br>
1. Check the name of the volume with: <code>lsblk</code> (e.g. xvdf) <br>
2. Create a directory where the volume will be mounted: <code>sudo mkdir /data</code><br>
3. Mount the volume to the directory: <code>sudo mount /dev/xvdf /data</code>
4. Change directory to the volume: <code>cd /data</code>

# Running Juicer Docker
Build a directory (e.g. /path/totestdir) with a sub-directory titled fastq. Transfer fastq files to your instance and put the fastqs in the fastq folder.<br>
Type <code>sudo docker run aidenlab/juicer:latest</code> After downloading the image, the usage message should appear.<br>
Run Juicer on the test set via <code>sudo docker run -v /path/to/testdir:/data aidenlab/juicer:latest -d /data</code>
