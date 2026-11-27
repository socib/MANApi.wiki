_The text is longer than 1048576 characters and has been visually truncated._

# MANApi Coastal Video-Monitoring System User Manual

## Installation, configuration and operation

## Version 1.0

SOCIB Beach Monitoring Facility

November 2026

[**Document Control**](#document-control)

[**Before You Begin**](#before-you-begin)

[**Overview**](#overview)

[**1. Hardware Assembly**](#1.-hardware-assembly)

[**2. Configure the RPi microSD Card from Scratch**](#2.-configure-the-rpi-microsd-card-from-scratch)

[**3. RPi Basic Configuration**](#3.-rpi-basic-configuration)

[**4. Create the Operational Account**](#4.-create-the-operational-account)

[**5. Directory Structure**](#5.-directory-structure)

[**6. Software Installation and Configuration**](#6.-software-installation-and-configuration)

[**7. IP Configuration**](#7.-ip-configuration)

[**8. SSH**](#8.-ssh)

[**9. Python Installation**](#9.-python-installation)

[**10. Crontab**](#10.-crontab)

[**11. Camera Configuration**](#11.-camera-configuration)

[**12. Clone a RPi MicroSD Card**](#12.-clone-a-rpi-microsd-card)

[**13. Configure a Cloned Image**](#13.-configure-a-cloned-image)

[**14. Camera Calibration**](#14.-camera-calibration)

[**15. Controlled Deployment with GitLab**](#15.-controlled-deployment-with-gitlab)

[**16. Operational Code on RPi**](#16.-operational-code-on-rpi)

[**17. Streaming**](#17.-streaming)

[**18. Troubleshooting**](#18.-troubleshooting)

[**19. Final Commissioning Checklist**](#19.-final-commissioning-checklist)

[**20. References**](#20.-references)

# **Document Control**

This page identifies the controlled version of the manual.

| Field | Value |
|-------|-------|
| **Document title** | MANApi Coastal Video Monitoring System User Manual |
| **Document owner** | SOCIB Beach Monitoring Facility |
| **Version** | 1.0 |
| **Revision date** | 26 November 2026 |
| **Author** | Francisco Fabián Criado-Sudau |
| **Supervision** | Francisco Fabián Criado-Sudau |
| **Involved Personnel** | Francisco Fabián Criado-Sudau, Benjamín Casas, Miquel Gomila, Josep Baeza, Jesús Soriano-González, Elena Sánchez-García, Àngels Fernández-Mora |
| **Citation DOI** | 10.25704/14qd-1n76 |

**Change history**

Version 1.0 - November 2026: initial public manual.

# **Before You Begin**

| Read first |
|------------|
| Read this section before connecting power, writing an operating-system image to a microSD card, or changing network and security settings. Obtain all site-specific values from the responsible system or network administrator before you start. |

## **Intended Audience and Scope**

This manual supports technicians, researchers and operators who install and maintain a MANApi unit. Familiarity with Linux, Raspberry Pi computers, networking or coastal video-monitoring systems is helpful but not essential. Each procedure is presented step by step so that readers with basic computer skills and limited specialist experience can follow it carefully. Network addressing, authentication policy and server permissions must be supplied by the responsible administrator.

This manual covers one MANApi unit from hardware assembly to commissioning, including operating-system preparation, accounts, networking, external configuration, sy, camera checks, scheduling, cloning, calibration and streaming.

## **How to Use This Manual**

* For a new unit, follow sections 1–11, then commission it using section 19. For a clone, follow sections 12–13 and repeat commissioning. For an existing station, use section 15 for updates and sections 16–18 for operation and diagnosis. Calibration and streaming are separate tasks in sections 14 and 17.
* Run commands on the Raspberry Pi unless the procedure explicitly names the laptop or GitLab. Commands omit terminal prompts so they can be copied. Replace every angle-bracket placeholder first; never paste an unresolved placeholder into a shell.
* Use the administrative account for commands that require sudo. Run MANApi and its crontab from the operational account.
* Run one command at a time and compare the result with the stated check or expected output before continuing.
* Keep the current SSH session open while changing SSH or firewall settings, and test a second session before closing the first.
* Stop if a check fails. Record the error and resolve it before moving to the next step.

## **Placeholder Reference**

Define these values once for each station and use them consistently. The final column provides an example; use the angle-bracket placeholder in all procedures until an approved station-specific value is available.

Use \<ADMIN_USER\> for administration and \<MANAPI_USER\> for the operational account. APP_PATH is the repository root, normally /home/\<MANAPI_USER\>/raspi; MANAPI_DIR_LOCAL is its manapi subdirectory with a trailing /. In commands run by the operational user, $HOME identifies that user’s home directory.

| Standard placeholder | Meaning | Example |
|----------------------|---------|---------|
| \<ADMIN_USER\> | Administrative account used for sudo tasks. | Organisation-approved administrator |
| \<MANAPI_USER\> | Unprivileged account that runs MANApi. | Organisation-approved runtime account |
| \<HOSTNAME\> | Unique hostname for one MANApi unit. | Unique device name |
| \<MANAPI_IP\> | Unique static IPv4 address. | Organisation-supplied IPv4 address |
| \<PREFIX_LENGTH\> | Network prefix length in CIDR notation. | 24 |
| \<GATEWAY_IP\> | IPv4 address of the network gateway. | Organisation-supplied value |
| \<DNS_IP\> | DNS resolver address. | Organisation-supplied value |
| \<SSH_PORT\> | Approved TCP port for SSH. | Organisation-supplied port |
| \<CONNECTION_NAME\> | NetworkManager wired-connection name. | Wired connection 1 |
| \<SERVER_SSH_PORT\> | Approved SSH port on the data server. | Organisation-supplied value |
| \<SD_PARTITION\> | One mounted partition on the microSD card. | /dev/sdX1 or /dev/mmcblk0p1 |
| \<ZABBIX_SERVER\> | Zabbix server or proxy hostname. | Organisation-supplied hostname |
| \<SERVER_HOST\> | Host name or IP address of the data server. | Organisation-supplied value |
| \<SERVER_USER\> | Restricted account used for uploads. | Organisation-supplied value |
| \<SERVER_PATH\> | Approved remote destination directory. | Organisation-supplied absolute path |
| \<REPOSITORY_URL\> | Public MANApi Git repository URL. | Release-maintainer-supplied value |
| \<STATION_ID\> | Unique station code. | Organisation-supplied station code |
| \<CAMERA_ID\> | Unique camera identifier within the station. | 01 |
| \<CLIENT_USER_HOST\> | User and hostname of the client computer; never copy it as part of a command. | Not included in copyable commands |
| \<SD_DEVICE\> | Whole microSD-card device, not a numbered partition. | /dev/sdX or /dev/mmcblk0 |
| \<IMAGE_FILE\> | Absolute path of the backup image. | /path/to/manapi_backup.img |
| \<MANAPI_HOME\> | Verified MANApi installation directory. | /home/\<MANAPI_USER\>/raspi/manapi/ |

## **Bill of Materials**

Confirm model compatibility before purchase. Record the manufacturer, part number and serial number of each installed component in the station asset record.

**Per Camera Unit**

| Item | Minimum or tested configuration | Quantity/check |
|------|---------------------------------|----------------|
| Raspberry Pi | RPi 4 Model B or RPi 5; 8 GB RAM configurations are reported as tested. | 1 |
| Camera | RPi HQ Camera with Sony IMX477R sensor. | 1 |
| Lens | Compatible C- or CS-mount lens selected for the required field of view. | 1 |
| Camera ribbon cable | Correct connector and length for the selected RPi model; Pi 5 requires its model-specific camera cable or adaptor. | 1 |
| PoE hardware | PoE HAT or HAT+ compatible with the selected RPi. | 1 |
| Cooling | Heat sink and airflow appropriate to the enclosure; active cooling is strongly recommended for RPi 5; already included in the PoE HAT used in this manual. | 1 set |
| microSD card | At least 32 GB; reputable high-endurance card suitable for continuous operation. | 1 + spare |
| Ethernet cable | Outdoor-rated Cat 5e or better. | 1 run |
| Mounting hardware | Corrosion-resistant camera, enclosure and structure fixings. | 1 set |

**Shared Station Equipment**

| Item | Requirement | Quantity/check |
|------|-------------|----------------|
| PoE switch or injectors | Enough compatible ports and continuous power budget for all cameras, including start-up margin. | 1 station set |
| UPS | Sized for the PoE switch, router and all MANApi units for the required run time. | 1 |
| Managed network | Approved VLAN/subnet, router or firewall, and a secure remote-access route. | Provided |
| Data server | Storage, restricted upload account, authorised public key, destination directories, quota and retention policy. | Provided |
| Commissioning computer | Laptop or desktop computer with network access and a microSD-card reader. | 1 |
| Local recovery peripherals | Compatible display, cable and USB keyboard for recovery if remote access fails. | 1 set |
| Calibration target | Flat checkerboard printed at verified scale and sized for the selected field of view. | 1 |
| Spares | At minimum: tested microSD card, camera cable, Ethernet lead and camera module. | Station stock |

## **Tested Hardware and Software Matrix**

**Prototype baseline**: RPi 4 Model B; RPi High Quality Camera with IMX477 sensor; RPi OS based on Debian 11 (Bullseye); legacy camera dependencies. Retain this combination for reference only.

**Operational reference**: RPi 5 with 8 GB RAM and HQ Camera (IMX477). Record the exact OS image, architecture, kernel, rpicam-apps, system Python and MANApi commit in each station’s release record.

## **Required Tools**

| Task | Tools |
|------|-------|
| **Operating-system preparation** | Commissioning computer, microSD-card reader, RPi Imager and screwdrivers. |
| **Initial recovery** | Compatible display and cable, USB keyboard and, if needed, a USB mouse. |
| **Network installation** | Known-good patch lead, cable tester and authorised access to the switch/router configuration. |

## **Network and Server Prerequisites**

The responsible administrator must supply and reserve the network values before installation. Do not guess addresses, ports or routing settings.

* One unique hostname and static IP address per MANApi unit, with prefix length, gateway and DNS resolver.
* An approved SSH port and remote-access route.
* A trusted management subnet for UFW rules and, if used, the Zabbix server or proxy address.
* Working DNS and NTP access; the reference deployment uses UTC.
* A switch port and PoE power allocation for each camera, with the MAC address recorded after first boot.
* A server-side upload account with least privilege, an authorised public key, a verified host-key fingerprint and write permission only to the required destination directories.
* Documented storage quota, free-space monitoring, retention and backup arrangements, plus a non-production test destination for commissioning.

## **Estimated Installation Time**

Allow approximately 5–9 hours of active work for the first unit, followed by at least one complete daylight and night-time operating cycle. Site access, purchasing, server preparation and camera calibration can extend the schedule. Additional units can be installed much more quickly by cloning the configured microSD-card image from the first unit and applying the unit-specific settings described later in this manual.

## **Glossary**

| Term | Meaning |
|------|---------|
| **2FA/MFA** | Two-factor or multi-factor authentication: login that requires more than one form of proof. |
| **CIDR/prefix length** | The /number that defines the network portion of an IP address, for example /24. |
| **CLI** | Command-line interface: a text-based way to operate the computer. |
| **cron/crontab** | Linux scheduler and the per-user schedule used to run MANApi tasks automatically. |
| **CSI** | Camera Serial Interface: the ribbon-cable interface between the camera and Raspberry Pi. |
| **DNS** | Domain Name System; resolves host names to IP addresses. |
| **Fail2ban** | A service that temporarily blocks addresses after repeated authentication failures. |
| **Host key fingerprint** | A short identifier used to verify that an SSH server is the expected device. |
| **MANApi** | A Raspberry Pi-based system for automated coastal video acquisition, image-product generation and transfer. |
| **microSD card** | Removable storage that contains RPi Pi OS, MANApi software and local data. |
| **NTP** | Network Time Protocol; synchronises the system clock. |
| **OS** | Operating system; this manual uses Raspberry Pi OS as its baseline. |
| **PAM** | Pluggable Authentication Modules; Linux authentication framework. |
| **Plan-view image** | A geometrically rectified, map-like view derived from an oblique camera image. |
| **PoE** | Power over Ethernet: electrical power and network data carried over the same Ethernet cable. |
| **PoE HAT** | A board fitted to a RPi Pi to receive compatible PoE power. |
| **Raspberry Pi / RPi** | The single-board computer that controls a MANApi camera. |
| **rpicam-apps** | RPi Pi camera command-line applications built on the libcamera camera stack. |
| **SMTP** | Simple Mail Transfer Protocol; sends email notifications. |
| **SSH** | Secure Shell: encrypted remote terminal access and file transfer. |
| **System Python** | The operating-system Python interpreter, /usr/bin/python3; MANApi dependencies are installed using apt. |
| **Timex** | A time-averaged image generated from a video sequence. |
| **Timestack** | A spatio-temporal image of pixel intensities sampled along a configured transect in successive video frames. |
| **TOTP** | Time-based one-time password generated by an authenticator application. |
| **UFW** | Uncomplicated Firewall: the host firewall configured on the RPi Pi. |
| **UPS** | Uninterruptible power supply used to support controlled operation or shutdown during a power failure. |
| **UTC** | Coordinated Universal Time; the reference time zone used by the MANApi schedule. |
| **Zabbix** | Optional infrastructure-monitoring platform used only when the organisation operates it. |

# **Overview**

MANApi records coastal video, produces snapshot, time-average, standard-deviation and timestack images, and transfers them to a server. Local files are retained when processing or delivery checks fail. Monitoring and logs support diagnosis.

# **1. Hardware Assembly**

With the Raspberry Pi (RPi) disconnected from power, fit the PoE HAT as shown below.

| ![image1](images/image1.png) | ![image2](images/image2.png) |
|:----------------------------:|:----------------------------:|

Figure 1. Fitting the PoE HAT to the RPi.

With the RPi Pi still disconnected from power, connect the camera ribbon cable as shown in Figure 2.

![image3](images/image3.png)

Figure 2. Connecting the camera module to the RPi.

**Enclosure and site installation**

* Fit the selected lens and set an initial focus and aperture in accordance with the lens manufacturer's instructions. RPi Camera [documentation](https://www.raspberrypi.com/documentation/computers/camera_software.html#introducing-the-raspberry-pi-cameras). See [this installation guide for camera-connection instructions.](https://roboticsbackend.com/raspberry-pi-camera-take-picture/)
* Install the RPi, cooling system and camera without twisting or loading the camera ribbon cable.
* Fit sealed cable entries and strain relief, inspect every enclosure seal and clean the optical window before deployment.
* Mount the enclosure only in the approved position and orientation. Connect Ethernet and PoE.
* At first boot, confirm the network link, fan operation and safe operating temperature.

# **2. Configure the RPi microSD Card from Scratch** {#2.-configure-the-rpi-microsd-card-from-scratch}

This section explains how to install RPi OS on a microSD card.

## **2.1 Install RPi Imager**

You need a microSD card with at least 32 GB of capacity, an SD card reader and a laptop or desktop computer. Download and install [RPi Imager](https://www.raspberrypi.com/software/) on the computer, insert the microSD card and follow the on-screen instructions. In RPi Imager, select the RPi model, operating system and microSD card, then open the OS customisation settings before writing the image.

Complete the OS customisation settings before writing the operating system to the microSD card:

Use the latest RPi OS release validated in the tested hardware and software matrix. The original prototype used RPi OS based on Debian 11 (Bullseye), with a RPi 4 and RPi High Quality Camera. While Bullseye provided a stable base for the initial deployment, upgrading to newer operating system releases—such as Debian 12 (Bookworm) or later OS builds—requires key software adaptations, particularly regarding legacy camera drivers and dependencies.

Before writing the card, select the approved OS image, hostname and administrator account. Configure a keyboard layout appropriate to the operator and set the device time zone to UTC. Figure 3 illustrates an older Imager interface; the written settings take precedence.

| ![Raspberry Pi Imager](images/image4.png) | ![Advanced options](images/image5.png) |
|:-----------------------------------------:|:--------------------------------------:|

_Figure 3. Writing RPi OS to the microSD card._

Save the customisation settings and click Write. The process may take several minutes. Assemble the RPi, PoE HAT, cooling system and HQ Camera while it completes.

When writing and verification are complete, eject the microSD card safely, insert it into the RPi and continue with the following configuration steps.

When you click Write, the computer may request an administrator password. If authorisation fails, verify the administrator credentials for the commissioning computer. If the microSD card is not detected, reinsert it or try another card reader. The duration depends on the card and reader.

# **3. RPi Basic Configuration**

The following steps outline the initial configuration of the RPi.

* Switch on the RPi.
* Navigate to the Main menu, then Preferences, and select RPi Configuration.

Configuration settings for a Spanish keyboard:

| Section | Setting | Value |
|---------|---------|-------|
| **Localisation: Locale** | Language | en (English) |
|  | Country | GB (United Kingdom) |
|  | Character Set | UTF-8 |
| **Localisation: Time zone** | Area | Etc |
|  | Location | GMT |
| **Localisation: Keyboard** | Model | Generic 105-key PC |
|  | Layout | Spanish |
|  | Variant | Spanish |

If the keyboard layout is incorrect after installation, run sudo raspi-config in a terminal, then:

* Select Localisation Options, then Change Keyboard Layout.
* Select Spanish and follow the prompts to save the setting.

As the administrator, set UTC and verify clock synchronisation before acquisition. Several script timestamps use local system time, while annual rotation and morning scheduling use UTC; these must agree.

XX-admin@XX-0X:\~$sudo timedatectl set-timezone Etc/UTC\ XX-admin@XX-0X:\~$timedatectl status\
XX-admin@XX-0X:\~$date -u

To reduce resource use, configure the RPi to boot to the command-line interface (CLI). Also disable Auto Login (Figure 4) to avoid starting a session automatically under the wrong account.

![image6](images/image6.png)

Figure 4. RPi OS boot configuration for terminal-only mode.

After restarting the RPi, sign in with your username and password. If a desktop environment is installed, you may start it from a locally attached console by running startx. Do not run startx through an SSH session.

# **4. Create the Operational Account**

For security reasons, create a dedicated operational account, \<MANAPI_USER\>, without administrator privileges.

Use the approved operational account and a unique hostname:

| User | \<MANAPI_USER\> |
|------|-----------------|
| **Password** | Set a strong, unique password; no default password |
| **Hostname** | \<HOSTNAME\> |

As the administrator, create the operational account:

| XX-admin@XX-0X:\~$sudo adduser \<MANAPI_USER\> |
|------------------------------------------------|

Enter a strong, unique password when prompted. The remaining fields (full name, room number and so on) are optional; press Enter to leave them blank. When the account has been created, sign out and sign in as \<MANAPI_USER\>.

Optional: install the Vim text editor.

| XX-admin@XX-0X:\~$sudo apt install vim |
|----------------------------------------|

Keep the operational account out of the sudo group. Grant camera access through the video group and any additional device groups required by the validated OS. Sign out and back in after changing membership.

| XX-admin@XX-0X:\~$sudo usermod -aG video \<MANAPI_USER\> |
|----------------------------------------------------------|

Confirm group membership as the operational user:

| XX-user@XX-0X:\~$id |
|---------------------|

The id command confirms the current account and group membership.

# **5. Directory Structure**

The target path $HOME/raspi is employed in all examples. Log in using administrative credentials to install Git if necessary (sudo apt install git). Afterwards, switch to the operational account and clone the maintainer-sanctioned repository. GitHub functions as the authoritative deployment reference for managed installations, serving as the official public codebase for the System of Coastal Observation and Forecasting of the Balearic Islands (SOCIB), though the platform was initially developed within GitLab. To execute controlled deployments via GitLab—highly advised across multi-camera operational setups—follow the detailed procedure provided in [section 15](#bookmark=id.u324lsb52stv).

Do not clone over an existing directory.

| XX-user@XX-0X:\~$git clone "\<REPOSITORY_URL\>" "$HOME/raspi" XX-user@XX-0X:\~$cd "$HOME/raspi" XX-user@XX-0X:\~$git checkout \<APPROVED_COMMIT_OR_TAG\> |
|----------------------------------------------------------------------------------------------------------------------------------------------------------|

For a GitLab-managed installation, obtain the approved clone URL and release it from the maintainer. Prepare the station locally before adding it to the deployment inventory in [section 15](#bookmark=id.u324lsb52stv).

![image7](images/image7.png)

Figure 5. MANApi system directory structure showing application code, external configuration, video, product, log, and state paths.

Configuration and run state are separate from application code. Create and maintain two configuration files under the operational user’s \~/.config/manapi/ directory: info.txt for acquisition and destination settings, and manapi.env for device identity and email credentials. Real configuration must remain outside the repository.

## **5.1 Create the external configuration directory**

Run as the operational user. On an existing station, back up the original configuration before migrating it. Do not overwrite an already configured file.

| XX-user@XX-0X:\~$umask 077 XX-user@XX-0X:\~$mkdir -p "$HOME/.config/manapi" XX-user@XX-0X:\~$chmod 700 "$HOME/.config/manapi" XX-user@XX-0X:\~$vim "$HOME/.config/manapi/info.txt" XX-user@XX-0X:\~$vim "$HOME/.config/manapi/manapi.env" XX-user@XX-0X:\~$chmod 600 "$HOME/.config/manapi/info.txt" \\ "$HOME/.config/manapi/manapi.env" |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

## **5.2 info.txt: acquisition and upload settings**

Use a \[MANAPI\] INI section with these 12 keys. Values in info.txt must be unquoted. Replace all placeholders and preserve the trailing / on directory values.

| Parameter | Value | Description |
|-----------|-------|-------------|
| **DirDest** | /home/\<MANAPI_USER\>/raspi/manapi/videos/ | Local destination directory for videos. |
| **DirSocib** | \<SERVER_PATH\>/ | Remote server destination directory. |
| **Portal** | \<SERVER_HOST\> | Remote server hostname or IP address. |
| **SshPort** | \<SERVER_SSH_PORT\> | SSH port for remote transfer. |
| **User** | \<SERVER_USER\> | Remote upload user account. |
| **CamModel** | RPi HQ Camera (IMX477) | Camera model description; set this to the installed model. |
| **TimestackTransect** | XXXX,XXX;XXXX,X | Two distinct endpoints in x,y;x,y pixels; each must lie inside the image. Only horizontal, vertical or 45-degree diagonal transects are accepted. |
| **VideoDuration** | 600 | Recording duration in seconds. |
| **VideoFps** | 7.5 | Frames per second for recording. |
| **ImageWidth** | 1920 | Frame width in pixels. |
| **ImageHeight** | 1080 | Frame height in pixels. |
| **TimestackOrientation** | N | N, E, S or W, normalised to upper case. These codes control image rotation/reflection; validate the resulting spatial and time axes for each camera. |

## **5.3 manapi.env: identity and protected email settings**

| Parameter | Value | Description |
|-----------|-------|-------------|
| **MANAPI_STATION** | \<STATION_CODE\> | Station identification code. |
| **MANAPI_SITE** | \<SITE_CODE\> | Site location code. |
| **MANAPI_DIR_LOCAL** | /home/\<MANAPI_USER\>/raspi/manapi/ | Absolute path to local installation. |
| **MANAPI_CAM_NAME** | 0X | Camera number identifier. |
| **MANAPI_MAIL_FROM** | \<SENDER_EMAIL\> | Sender email address for notifications. |
| **MANAPI_MAIL_PASS** | \<APP_PASSWORD\> | Application password for the supported SMTP account. |
| **MANAPI_MAIL_DEST** | \<RECIPIENT_EMAIL\> | Recipient email address(es). |

Use the approved station and site codes from the working installation. MANAPI_CAM_NAME is the camera number, for example 01. MANAPI_DIR_LOCAL must be absolute and end in /. Multiple email recipients are comma-separated. The loader reads this explicit file with interpolation disabled; do not rely on shell exports or variable expansion.

Do not repeat Station, Site, DirLocal, CamName, MailFrom, MailPass or MailDest in info.txt: the loader rejects these legacy keys. manapi.env uses KEY=value lines; use dotenv quoting where needed for a password containing spaces or #, without printing its value.

The directory and manapi.env must belong to the operational user and deny group/other access (normally 700 and 600). Keep info.txt at 600 as well. Check ownership with ls -ld and ls -l without printing contents. MANAPI_DIR_LOCAL is literal: do not write $HOME or \~ inside the file. Protect credentials from Git, job logs and screenshots.

## **5.4 Local directories and migration checks**

| XX-user@XX-0X:\~$mkdir -p "$HOME/raspi/manapi/videos" \\ "$HOME/raspi/manapi/images" \\ "$HOME/raspi/manapi/scripts/logs" |
|---------------------------------------------------------------------------------------------------------------------------|

These commands use the standard layout. If MANAPI_DIR_LOCAL differs, create the corresponding directories there and verify write access as the operational user. Validate configuration after installing the dependencies in [section 9](#bookmark=id.r2ubol9e7hkn).

# **6. Software Installation and Configuration** {#6.-software-installation-and-configuration}

This section describes how to install and configure the software required to operate MANApi.

## **6.1 Update RPi OS**

Log in as the \<ADMIN_USER\> user to continue. First, update the system:

| XX-admin@XX-0X:\~$sudo apt update |
|-----------------------------------|

Then upgrade the system:

| XX-admin@XX-0X:\~$sudo apt upgrade |
|------------------------------------|

If you are using a preconfigured image, go to [section 13](#bookmark=id.r31mjds010pz), Configure a Cloned Image.

Install the automatic security-update service:

| XX-admin@XX-0X:\~$sudo apt install unattended-upgrades |
|--------------------------------------------------------|

## **6.2 Install and Configure Supporting Software**

### **6.2.1 Fail2ban**

Fail2ban can block repeated failed SSH logins. Put local overrides in /etc/fail2ban/jail.d/manapi.local, leaving the packaged jail.conf unchanged. The example below retains the original policy of three failures in 24 hours and a 31-day ban.

| XX-admin@XX-0X:\~$sudo apt install fail2ban |
|---------------------------------------------|

Create a site-specific Fail2ban configuration file:

| XX-admin@XX-0X:\~$sudo nano /etc/fail2ban/jail.d/manapi.local |
|---------------------------------------------------------------|

Set the actual SSH port in this jail:

| \[sshd\]enabled = truebackend = systemdport = \<SSH_PORT\>bantime = 2678400 findtime = 86400 maxretry = 3 |
|---------------------------------------------------------------------------------------------------------------|

Validate and activate the jail, then check that sshd is listed:

XX-admin@XX-0X:\~$sudo fail2ban-client -t\ XX-admin@XX-0X:\~$sudo systemctl restart fail2ban\
XX-admin@XX-0X:\~$sudo fail2ban-client status sshd

### **6.2.2 Zabbix**

Use Zabbix only if your organisation operates a compatible monitoring service. This section configures the RPi agent; server-side configuration is outside the scope of this manual.

Install Zabbix:

| XX-admin@XX-0X:\~$sudo apt install zabbix-agent |
|-------------------------------------------------|

Edit the configuration file:

| XX-admin@XX-0X:\~$sudo vim /etc/zabbix/zabbix_agentd.conf |
|-----------------------------------------------------------|

Set each parameter once, using the organisation’s agreed agent mode, ports and hostname. Do not retain duplicate active Server or ServerActive lines:

| Parameter | Value |
|-----------|-------|
| Server | \<ZABBIX_SERVER\> |
| ListenPort | \<ZABBIX_AGENT_PORT\> |
| ServerActive | \<ZABBIX_SERVER\>:\<ZABBIX_SERVER_PORT\> |
| Hostname | \<HOSTNAME\> |

Finally, restart the Zabbix agent:

| XX-admin@XX-0X:\~$sudo service zabbix-agent restart |
|-----------------------------------------------------|

Check the status of the Zabbix agent:

| XX-admin@XX-0X:\~$sudo service zabbix-agent status |
|----------------------------------------------------|

To stop and disable the Zabbix agent, run:

| XX-admin@XX-0X:\~$sudo systemctl disable --now zabbix-agent |
|-------------------------------------------------------------|

### **6.2.3 Firewall**

UFW controls network traffic to and from the RPi. Install it with:

| XX-admin@XX-0X:\~$sudo apt install ufw |
|----------------------------------------|

Before enabling UFW, allow the configured SSH port so that you do not lock yourself out:

| XX-admin@XX-0X:\~$sudo ufw allow from \<MANAGEMENT_CIDR\> to any port \<SSH_PORT\> proto tcp |
|----------------------------------------------------------------------------------------------|

For temporary streaming access, allow TCP port 8554 only from the trusted management subnet:

| XX-admin@XX-0X:\~$sudo ufw allow from \<MANAGEMENT_CIDR\> to any port 8554 proto tcp |
|--------------------------------------------------------------------------------------|

Also permit the authorised deployment/jump-host source and any configured Zabbix source as required. Review the rules before enabling UFW; retain a local recovery route and test a second SSH session.

| XX-admin@XX-0X:\~$sudo ufw enable |
|-----------------------------------|

After streaming, remove the temporary rule:

| XX-admin@XX-0X:\~$sudo ufw delete allow from \<MANAGEMENT_CIDR\> to any port 8554 proto tcp |
|---------------------------------------------------------------------------------------------|

### **6.2.4 Google Authenticator**

A time-based one-time password (TOTP) application generates codes for two-factor authentication (2FA). For MANApi, it adds a second factor to SSH authentication. Log in as "\<ADMIN_USER\>" and install it:

| XX-admin@XX-0X:\~$sudo apt-get install libpam-google-authenticator |
|--------------------------------------------------------------------|

Edit the SSH server configuration:

| XX-admin@XX-0X:\~$sudo vim /etc/ssh/sshd_config |
|-------------------------------------------------|

Enable keyboard-interactive authentication only as part of the administrator-approved SSH/PAM policy. Complete both SSH and PAM changes before reloading the service. Retain the current connection and a local recovery route.

| XX-admin@XX-0X:\~$sudo sshd -t |
|--------------------------------|

Edit the SSH PAM configuration:

| XX-admin@XX-0X:\~$sudo vim /etc/pam.d/sshd |
|--------------------------------------------|

PAM integration is configured and tested together with SSH authentication.

Initialise the TOTP secret for \<MANAPI_USER\>:

| XX-user@XX-0X:\~$google-authenticator |
|---------------------------------------|

Repeat this step for every newly imaged or cloned microSD card.

Follow the prompts, scan the QR code with a TOTP application and store the emergency recovery codes in an access-controlled password manager. Do not store them on the RPi or with the deployed device.

Keep the current SSH session open. Validate the configuration, reload SSH and test a second session before closing the first:

| XX-admin@XX-0X:\~$sudo sshd -t XX-admin@XX-0X:\~$sudo systemctl reload ssh |
|----------------------------------------------------------------------------|

Expected result: sshd -t reports no error and a second human session follows the approved authentication policy. Also verify the separately approved non-interactive CI authentication route before enabling GitLab deployment.

### **6.2.5 UPS Monitoring**

We strongly recommend integrating a compatible uninterruptible power supply (UPS). When correctly configured, it can provide outage notification and controlled shutdown. The reference deployment used apcupsd; configuration depends on the UPS model.

# **7. IP Configuration**

This section describes the wired-network configuration used by MANApi.

## **7.1 Disable Wi-Fi and Bluetooth**

After confirming that the wired Ethernet connection works, disable Wi-Fi and Bluetooth by editing config.txt:

| XX-admin@XX-0X:\~$sudo nano /boot/firmware/config.txt |
|-------------------------------------------------------|

On current RPi OS, use /boot/firmware/config.txt; older images may use /boot/config.txt. Confirm the actual file before editing. Under \[all\], add dtoverlay=disable-wifi and dtoverlay=disable-bt as shown in Figure 6.

![image8](images/image8.png)

Figure 6. Firmware configuration file.

Reboot the RPi, then verify that no wireless network interface is present:

| XX-admin@XX-0X:\~$ip a |
|------------------------|

## **7.2 IP Configuration Details**

Assign a unique IP address to each MANApi unit. Configure the static IP address manually. First, list the NetworkManager connections:

| XX-admin@XX-0X:\~$nmcli connection show |
|-----------------------------------------|

Use the exact Ethernet profile name returned by nmcli. If only `lo` appears, identify the Ethernet device and create its profile from the local console:

| XX-admin@XX-0X:\~$nmcli device status XX-admin@XX-0X:\~$sudo nmcli connection add type ethernet ifname \<ETH_INTERFACE\> \\ con-name "MANApi Ethernet" |
|--------------------------------------------------------------------------------------------------------------------------------------------------------|

Use MANApi Ethernet as \<CONNECTION_NAME\> in the next commands. Confirm the interface is managed by NetworkManager before adding a profile.

Replace the placeholders below with values supplied by your network administrator:

| XX-admin@XX-0X:\~$sudo nmcli connection modify "\<CONNECTION_NAME\>" ipv4.addresses \<MANAPI_IP\>/\<PREFIX_LENGTH\> ipv4.gateway \<GATEWAY_IP\> ipv4.dns "\<DNS_IP\>" ipv4.method manual |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

From the local console, or with an approved recovery route available, reactivate the connection. Changing the address will interrupt an SSH session:

| XX-admin@XX-0X:\~$sudo nmcli connection down "\<CONNECTION_NAME\>" XX-admin@XX-0X:\~$sudo nmcli connection up "\<CONNECTION_NAME\>" |
|-------------------------------------------------------------------------------------------------------------------------------------|

After reconnecting, verify network connectivity:

| XX-admin@XX-0X:\~$ping -c 3 \<GATEWAY_IP\>XX-admin@XX-0X:\~$getent hosts \<SERVER_HOST\> |
|-------------------------------------------------------------------------------------------|

Verify that the expected static IP address is assigned:

| XX-admin@XX-0X:\~$ip a |
|------------------------|

# **8. SSH**

This section explains how to enable and secure SSH access.

## **8.1 Enabling SSH**

Enable the SSH service using one of the following methods (Figure 7):

* Go to Preferences.
* Select RPi Configuration.
* Navigate to the Interfaces tab.

![image9](images/image9.png)

Figure 7. Enabling SSH in RPi Configuration.

On a CLI-only system, enable and start SSH with:

| XX-admin@XX-0X:\~$sudo systemctl enable --now ssh |
|---------------------------------------------------|

If SSH is not working, check the status of the SSH service:

| XX-admin@XX-0X:\~$sudo systemctl status ssh |
|---------------------------------------------|

## **8.2 Limit SSH Access**

Restrict SSH to approved operational, deployment and recovery accounts. Keep a tested administrative recovery route; an AllowUsers rule applies to every connection.

In the SSH server configuration, allow only the approved operational account and any explicitly authorised recovery/deployment accounts:

| AllowUsers \<MANAPI_USER\> \<APPROVED_RECOVERY_USER\> Replace the recovery placeholder with an explicitly authorised account, or omit it only when a separate recovery route is already tested. |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

Use only approved operational and recovery accounts in SSH access restrictions.

Check syntax before reloading SSH, then test a second connection:

| XX-admin@XX-0X:\~$sudo sshd -tXX-admin@XX-0X:\~$sudo systemctl reload ssh |
|----------------------------------------------------------------------------|

## **8.3 SSH Public Keys**

Configure SSH key authentication so that authorised client computers can connect securely without using the account password alone.

Use a separate key pair for each operator or client device. Copy only the public key to the RPi. Keep personal private keys on their client devices. GitLab deployment uses a separate machine key held in a protected CI/CD File variable, as described in [section 15](#bookmark=id.u324lsb52stv).

### **8.3.1 Laptop/PC to RPi**

Run the following commands on the laptop or desktop computer from which you will connect.

First, check whether a public key already exists:

| XX-user@XX-0X:\~$ls -l "$HOME/.ssh/"\*.pub |
|--------------------------------------------|

If id_ed25519.pub (or another .pub file) exists, you already have a public key. Otherwise, generate an Ed25519 key pair:

| XX-user@XX-0X:\~$ssh-keygen -t ed25519 |
|----------------------------------------|

Copy the public key to the RPi:

| XX-user@XX-0X:\~$ssh-copy-id -p \<SSH_PORT\> \<MANAPI_USER\>@\<MANAPI_IP\> |
|----------------------------------------------------------------------------|

### **8.3.2 SSH Public Key Error and Solution**

After re-imaging a RPi or reusing an IP address, SSH may display this warning:

"WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!... Host key verification failed"

First verify the new host-key fingerprint through a trusted channel. If the change is expected, remove the obsolete entry from known_hosts. On the client computer, remove the verified obsolete entry using the same hostname and port as the connection:

| XX-user@XX-0X:\~$ssh-keygen -R "\[\<MANAPI_IP\>\]:\<SSH_PORT\>" |
|-----------------------------------------------------------------|

Reconnect only after verifying the new fingerprint. If an editor or remote-development session consumes resources, inspect its processes and close unused sessions.

# **9. Python Installation**

## **9.1 Install system-Python dependencies**

As \<ADMIN_USER\>, install the required Debian/RPi OS packages. The operational interpreter is /usr/bin/python3; no virtual environment is required.

| XX-admin@XX-0X:\~$sudo apt updateXX-admin@XX-0X:\~$sudo apt install python3-numpy python3-opencv python3-numexpr \\ python3-pexpect python3-psutil python3-matplotlib python3-dotenv \\ git rsync openssh-client curl toilet |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

As \<MANAPI_USER\>, verify the imports using the exact interpreter used by cron:

| XX-user@XX-0X:\~$/usr/bin/python3 -c "import numpy, cv2, numexpr, pexpect, psutil, matplotlib; from dotenv import dotenv_values; print('OK')" |
|-----------------------------------------------------------------------------------------------------------------------------------------------|

Use apt for the station’s system-Python packages. The GitLab build/test container may install requirements with pip; it is a separate environment.

| XX-user@XX-0X:\~$command -v rpicam-hello rpicam-vid vcgencmd rsync ssh curl tail toiletXX-user@XX-0X:\~$/usr/bin/python3 --version |
|-------------------------------------------------------------------------------------------------------------------------------------|

Expected result: the import test prints OK, and the required executable paths are reported. Use the validated OS camera packages if rpicam-apps are missing.

## **9.2 Validate configuration and perform controlled tests**

| XX-user@XX-0X:\~$cd "$HOME/raspi/manapi/scripts" XX-user@XX-0X:\~$/usr/bin/python3 check_manapi_config.py XX-user@XX-0X:\~$/usr/bin/python3 check_manapi_config.py --runtime XX-user@XX-0X:\~$/usr/bin/python3 -m py_compile ./\*.py |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

The plain validator loads the 19-value configuration interface and checks its types and transect/orientation. Add --runtime on the RPi to check packages, commands, directories, positive numeric values and shutdown-related checks. Neither mode proves a live camera capture, SSH upload or actual shutdown permission. The normal check does not send mail; --send-test-email explicitly requests one message.

The shared readInfo() interface contains 19 values: indices 0–16 are strings, index 17 is the parsed pair of pixel endpoints, and index 18 is the orientation string. Keep the validator and entry points from the same release.

Before a controlled test, ensure no scheduled capture, night processing or stream is using the camera. Use a backed-up test station and a test destination. A 20-second recording at the production frame rate can be used after temporarily setting VideoDuration = 20. Keep that duration for its night-processing test; otherwise the retained short video will fail the restored 600-second completeness threshold. Restore production settings after the test data are accounted for.

XX-user@XX-0X:\~$/usr/bin/python3 pythonDaytime.py

Run pythonMonitor.py with /usr/bin/python3 and confirm new temperature and CPU/RAM readings for at least 90 seconds, then stop the manual test and confirm its process has exited. Ctrl+C may leave worker threads running; if necessary, terminate only the identified test monitor with kill -TERM \<MONITOR_PID\>. Restore the established monitor startup procedure after the test. Perform night-time tests only with backed-up test data because verified workflows can delete local files. Complete a full operational cycle.

# **10. Crontab**

MANApi uses the \<MANAPI_USER\> crontab to schedule its workflows. List the current entries with:

| XX-user@XX-0X:\~$crontab -l |
|-----------------------------|

Edit the operational user’s crontab:

| XX-user@XX-0X:\~$crontab -e |
|-----------------------------|

![image10](images/image10.png)

Figure 8. Crontab editor selection prompt.

Choose an editor when prompted, then add the following lines. The schedule is in the RPi's configured time zone (UTC for the reference deployment):

0 5-19 \* \* \* /usr/bin/python3 /home/\<MANAPI_USER\>/raspi/manapi/scripts/pythonDaytime.py

0 22 \* \* \* /usr/bin/python3 /home/\<MANAPI_USER\>/raspi/manapi/scripts/pythonNight.py

@reboot /usr/bin/python3 /home/\<MANAPI_USER\>/raspi/manapi/scripts/pythonMonitor.py

The breakdown of these scheduled commands is as follows:

* Daytime: hourly at the configured daylight hours.
* Night processing: once daily at 22:00 UTC in the example.
* System monitor: one instance at boot.
* Morning report: called by daytime detection during hour 08 UTC.

The example records at fixed UTC hours; it does not calculate sunrise or sunset. Adjust the acquisition hours for the site and season. The 08:00 UTC daytime run triggers the morning report. Restart the existing monitor once after deployment and confirm fresh readings from both workers.

Check the crontab to be sure the changes were saved correctly:

| XX-user@XX-0X:\~$crontab -l |
|-----------------------------|

Cron installs the new crontab when you save it; a service restart is normally unnecessary. Verify that the service is active:

| XX-user@XX-0X:\~$systemctl is-active cron |
|-------------------------------------------|

If the service is not active, inspect its status from the \<ADMIN_USER\> account:

| XX-admin@XX-0X:\~$sudo systemctl status cron |
|----------------------------------------------|

The operational user needs no general sudo access for its own crontab. Emergency temperature shutdown is a separate, narrowly authorised system action; see [section 16.3](#bookmark=id.dwoe7qdhme54).

The administrator must configure and verify the limited shutdown permission required by measure_cpu_temp(). Do not grant unrestricted sudo to the operational account. Test the approved action on a non-operational unit and retain a recovery route.

# **11. Camera Configuration**

## **11.1 RPi HQ Camera Specifications**

* Sensor: Sony IMX477R CMOS colour
* Resolution: 12.3 megapixels, 4,056 × 3,040
* Sensor diagonal: 7.9 mm
* Board size: 38 mm × 38 mm
* Lens compatibility: C-mount and CS-mount lenses
* Ribbon cable length: 20 cm, supplied with the camera
* RPi compatibility: compatible with models that provide a CSI camera connector; the required ribbon cable depends on the RPi model

## **11.2 Enable the Camera**

Once the camera is installed, test it using the rpicam-apps supplied with your chosen version of RPi OS, such as rpicam-hello, rpicam-still and rpicam-vid.

Use the OS release and libcamera/rpicam-apps versions validated for the deployed MANApi commit. Test a new OS release before changing production units.

In RPi OS Bookworm, an official camera is normally detected automatically. If it is not detected, check:

| XX-admin@XX-0X:\~$sudo vim /boot/firmware/config.txt |
|------------------------------------------------------|

Confirm that camera_auto_detect=1 is set; this is the default.

To test camera initialisation on a headless system, run:

| XX-user@XX-0X:\~$rpicam-hello --timeout 5000 --nopreview |
|----------------------------------------------------------|

The command should finish after five seconds without reporting a camera error.

To list the connected cameras:

| XX-user@XX-0X:\~$rpicam-hello --list-cameras |
|----------------------------------------------|

# **12. Clone a RPi MicroSD Card**

After configuring the first MANApi unit, you can clone its microSD card and then complete the station-specific steps for another camera.

## **12.1 Back Up the RPi MicroSD Card**

### **12.1.1 microSD Card**

Shut down the source RPi cleanly, disconnect power and remove its card. Insert the card into the commissioning computer and identify it by size, model and mount points:

| XX-admin@XX-0X:\~$lsblk -o NAME,SIZE,MODEL,FSTYPE,MOUNTPOINTS |
|---------------------------------------------------------------|

This lists the storage devices, partitions and mount points.

### **12.1.2 Find Device**

Identify the whole microSD-card device from its size and model (for example, /dev/sdX or /dev/mmcblk0). Do not select an individual partition such as /dev/sdX1. Record the device name and verify it again before using dd.

### **12.1.3 Create the Image File**

Unmount every mounted partition on the source card first (sudo umount \<SD_PARTITION\>, repeated for each mounted partition). Read the whole card into a new image file on a different drive with sufficient space:

| XX-admin@XX-0X:\~$sudo dd if=\<SD_DEVICE\> of="\<IMAGE_FILE\>" bs=4M status=progress conv=fsync |
|-------------------------------------------------------------------------------------------------|

Use the same image filename when restoring. Never read a live, mounted source filesystem as a consistent operational backup.

Caution: double-check the device and file paths before running dd. An incorrect path can destroy data on another drive.

The cloning process may take some time depending on the size of the microSD card. Because status=progress is used, dd reports progress until the copy is complete.

Once you are ready to restore the backed-up image, follow the instructions below:

## **12.2 Restore the Image to a MicroSD Card**

### **12.2.1 Identify and Unmount the Target Card**

Insert the target microSD card into the computer. Identify it with `lsblk`, then unmount every mounted partition on that card before restoring the image:

Unmount only partitions on the verified target card; repeat the command for each mounted partition. The target must be at least as large in bytes as the source image.

| XX-admin@XX-0X:\~$lsblk -o NAME,SIZE,MODEL,FSTYPE,MOUNTPOINTSXX-admin@XX-0X:\~$sudo umount \<SD_PARTITION\> |
|--------------------------------------------------------------------------------------------------------------|

### **12.2.2 Write the Image**

After verifying the target device once more, write the image to the whole microSD-card device:

| XX-admin@XX-0X:\~$sudo dd if="\<IMAGE_FILE\>" of=\<SD_DEVICE\> bs=4M status=progress conv=fsync |
|-------------------------------------------------------------------------------------------------|

This command reverses the cloning process, using the backup image as the input file (**if**) and the target microSD-card device as the output file (**of**).

**Warning: verify the input and output paths before pressing Enter. An incorrect output device can irreversibly destroy data on another drive.**

When dd completes, run sync, wait for it to finish, eject the card safely and insert it into the RPi.

Further background is available at this [link](https://beebom.com/how-clone-raspberry-pi-sd-card-windows-linux-macos/).

# **13. Configure a Cloned Image**

After cloning the MANApi image, complete the following station-specific steps before deployment:

Keep a cloned unit isolated until its identity and credentials are unique. The image contains \~/.config/manapi/, SSH material and potentially TOTP secrets. Have the administrator regenerate the required machine identity and SSH host keys, then record the new host-key fingerprint.

1. Change the hostname:

| XX-user@XX-0X:\~$su \<ADMIN_USER\> XX-admin@XX-0X:\~$sudo hostnamectl set-hostname \<HOSTNAME\> |
|-------------------------------------------------------------------------------------------------|

Then update the hostname entry in /etc/hosts:

| XX-admin@XX-0X:\~$sudo vim /etc/hosts |
|---------------------------------------|

2. If you are using a Zabbix agent, update it with the new hostname:

| XX-admin@XX-0X:\~$sudo vim /etc/zabbix/zabbix_agentd.conf |
|-----------------------------------------------------------|

3. Configure the IP address as explained in [section 7.2](#bookmark=id.fpjwpprczjqv). Once it is configured, connect to the RPi with an SSH client to continue the configuration.
4. Update the system as described in [section 6.1.](#bookmark=id.d0ufan9mrdht)
5. Initialise TOTP authentication for \<MANAPI_USER\>:

| XX-user@XX-0X:\~$google-authenticator |
|---------------------------------------|

Scan the QR code as described in [section 6.2.4](#bookmark=id.6j6869uu6uzm), Google Authenticator.

Update both \~/.config/manapi/info.txt and \~/.config/manapi/manapi.env with the new unit’s station/site codes, camera number, paths, destinations and authorised email settings. Verify ownership and permissions, run [section 9](#bookmark=id.r2ubol9e7hkn) checks and update the unit’s SSH inventory and pinned host key before adding it to DEPLOY_HOSTS. Complete [section 19](#bookmark=id.ppxuizrx4yec) before service.

# **14. Camera Calibration**

Each camera must be calibrated to estimate the parameters required for many applications like the generation of plan-view images.

Capture approximately 20 sharp checkerboard images at varied positions and orientations, with the pattern covering the field of view. Record the board geometry and use the same focus, lens and image geometry as operational acquisition. If the repository includes camera_snaps.py and camera_calibration.py, follow their validated usage to estimate and save camera parameters. The six operational scripts do not perform calibration or generate plan-view images. Keep the calibration record and downstream processing configuration with the station record.

# **15. Controlled Deployment with GitLab**

This step is optional, though strongly recommended for stations with multiple cameras. GitLab updates application files while retaining station configuration and data. Complete sections [5](#bookmark=id.chtgt8oosd2k), [9](#bookmark=id.r2ubol9e7hkn) and [10](#bookmark=id.p6syeaxyusfv) first. Sections [15.1](#bookmark=id.gmyizzmkeppk)–[15.10](#bookmark=id.6qsptitdxs3y) cover initial setup and recovery; section [15.11](#bookmark=id.a2ak5wssvy9q) is the routine laptop-to-production procedure. The job names below describe the reference pipeline: inspect the committed .gitlab-ci.yml before use.

## **15.1 Back up and prepare one test unit**

Example layout: project \<GITLAB_PROJECT\>, branch test-branch, operational account \<MANAPI_USER\>, APP_PATH=/home/\<MANAPI_USER\>/raspi, first target \<TEST_HOST_1\>. Replace all placeholders with your own approved values. As the operational user, back up scripts, external configuration and crontab:

| XX-user@XX-0X:\~$umask 077 XX-user@XX-0X:\~$BACKUP="$HOME/manapi_backup\_$(date +%Y%m%d\_%H%M%S)" XX-user@XX-0X:\~$mkdir -p "$BACKUP" XX-user@XX-0X:\~$cp -a "$HOME/raspi/manapi/scripts" "$BACKUP/scripts" XX-user@XX-0X:\~$cp -a "$HOME/.config/manapi" "$BACKUP/config" XX-user@XX-0X:\~$crontab -l \> "$BACKUP/crontab.txt" |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

A new account may have no crontab; record that condition. Protect the backup because it includes credentials. Confirm system Python, external configuration, write permissions and SSH/rsync connectivity before deploying.

## **15.2 Prepare the repository on the workstation**

| XX-user@XX-0X:\~$git clone "\<GITLAB_CLONE_URL\>" raspi XX-user@XX-0X:\~$cd raspi XX-user@XX-0X:\~$git switch test-branch XX-user@XX-0X:\~$git pull --ff-only origin test-branch XX-user@XX-0X:\~$git status |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

For a maintenance update, copy the approved files into manapi/scripts/ under their canonical names. If the test unit is the approved source, the following laptop command copies the current six-file set:

| XX-user@XX-0X:\~$for f in pythonDaytime.py pythonMonitor.py pythonNight.py \\ pythonNotify.py pythonvideoFunctions.py check_manapi_config.py; do scp "\<TEST_HOST_1\>:/home/\<MANAPI_USER\>/raspi/manapi/scripts/$f" manapi/scripts/ done |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

Keep real configuration, data and logs outside Git and commit only sanitised examples.

| XX-user@XX-0X:\~$python3 -m py_compile manapi/scripts/\*.py XX-user@XX-0X:\~$git diff --check XX-user@XX-0X:\~$git diff --stat XX-user@XX-0X:\~$git diff |
|----------------------------------------------------------------------------------------------------------------------------------------------------------|

Inspect every intended change and any new files for credentials and station-specific data. Syntax checks and CI tests do not establish camera, upload or cleanup correctness.

## **15.3 Install and verify the generic pipeline**

Place the maintainer-reviewed pipeline at the repository root as .gitlab-ci.yml, including its leading dot. Verify that test-branch runs build_job and test_job automatically, followed by manual preview_test and deploy_test. The default production branch uses manual preview_prod and deploy_prod after build/test.

Required behaviour: use pinned host keys; read SSH File variables as files; exclude .config/, .env files, info.txt, videos/, images/, logs/ ; omit rsync --delete. Deployment must not edit cron, services or device configuration. The sync may include other tracked application files such as picam and README content; review the complete dry-run.

| XX-user@XX-0X:\~$ls -la .gitlab-ci.yml XX-user@XX-0X:\~$git status |
|--------------------------------------------------------------------|

Confirm the pipeline source and its environment names before configuring variables.

## **15.4 Configure project CI/CD variables**

In [GitLab](http://github), open Settings → CI/CD → Variables. Set the global variables TEST_BRANCH=test-branch and DEPLOY_RUNNER_TAG=rsync with environment scope \*. The runner tag must match an available deployment runner. Keep variable expansion off.

Create the following six variables with an environment scope test. Use separate production-scoped values for the production environment; do not reuse test inventory by accident.

| Variable Name | Type | Value |
|---------------|------|-------|
| **APP_PATH** | Variable | /home/\<MANAPI_USER\>/raspi |
| **SSH_USER** | Variable | \<MANAPI_USER\> |
| **DEPLOY_HOSTS** | Variable | \<TEST_HOST_1\> |
| **SSH_MANAPI_KEY** | File | \<deployment private key\> |
| **MANAPI_SSH_CONFIG** | File | \<SSH inventory\> |
| **SSH_KNOWN_HOSTS** | File | \<verified host keys\> |

Protect deployment variables and protect the deployment branches. Restrict who can run deployment jobs; configure protected environments where available. Confirm the YAML environment names match the variable scopes exactly (test and production).

## **15.5 Configure the SSH inventory and host keys**

For the first test, MANAPI_SSH_CONFIG contains only the first target:

| Configuration Parameter | Placeholder/Value | Description |
|-------------------------|-------------------|-------------|
| **Host** | \<TEST_HOST_1\> | Host alias used for target identification |
| **HostName** | \<TEST_HOSTNAME_OR_IP\> | Destination hostname or IP address |
| **Port** | \<SSH_PORT\> | Target SSH connection port |
| **HostKeyAlias** | \<TEST_HOST_1\> | Alias for SSH host key lookup |

Read the server public host key through a trusted station session or local console:

XX-admin@XX-0X:\~$cat /etc/ssh/ssh_host_ed25519_key.pub

Store its key type and complete public-key data in SSH_KNOWN_HOSTS, prefixed by the inventory alias. Do not use the example ellipsis as key data:

\<TEST_HOST_1\> ssh-ed25519 \<COMPLETE_VERIFIED_PUBLIC_HOST_KEY\>

Match DEPLOY_HOSTS, Host/HostKeyAlias and the known-hosts alias exactly.

## **15.6 Configure a dedicated deployment key**

Use a dedicated unencrypted machine key authorised for the deployment account on each target. Store its complete OpenSSH private-key contents in SSH_MANAPI_KEY as a File variable, with Unix line endings and a final newline. The public counterpart belongs in the target account’s authorised keys; do not put the private key on the RPi or in the repository.

A GitLab File variable contains the path to a temporary file at job runtime. The pipeline must read that file rather than echoing its path as if it were the key. Confirm that the authorised CI route works without a password or TOTP prompt. Human access and unattended deployment require separately validated authentication policies.

## **15.7 Commit, preview and deploy to test**

Stage only the intended changed files, including the reviewed YAML and any new validator/support modules. Review the staged diff before committing:

| XX-user@XX-0X:\~$git add \<REVIEWED_FILE_PATHS\> XX-user@XX-0X:\~$git diff --cached --check XX-user@XX-0X:\~$git diff --cached XX-user@XX-0X:\~$git commit -m "Update MANApi system Python and external configuration" XX-user@XX-0X:\~$git push origin test-branch |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

Record the commit SHA and review the pipeline started by this push.

In Build → Pipelines, confirm build_job and test_job pass. A Blocked status may simply mean a manual job is waiting. Run preview_test; verify the commit SHA, Selected targets line, remote preflight and itemised rsync dry-run. Configuration, images, videos and logs must be absent from the transfer list.

Only after a successful preview for the exact revision, inventory and target list, run deploy_test manually. Leave run-time variable overrides empty unless explicitly required. Repeat the preview if code, variables or target selection changes. Schedule deployment outside acquisition/processing activity because in-place rsync is not an atomic release switch.

## **15.8 Verify the deployed unit**

| XX-user@XX-0X:\~$cd "$HOME/raspi" XX-user@XX-0X:\~$/usr/bin/python3 manapi/scripts/check_manapi_config.py XX-user@XX-0X:\~$/usr/bin/python3 -m py_compile manapi/scripts/\*.py XX-user@XX-0X:\~$crontab -l |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

Repeat the controlled daytime test and inspect remote products. Verify the two external configuration files retain their content, owner and permissions. Confirm cron still uses /usr/bin/python3. Restart the monitor in a controlled maintenance window if its code changed; deployment does not restart it. Record the pipeline URL, deployed commit, target list and operating-cycle results.

## **15.9 Add targets and promote to production**

Prepare \<TEST_HOST_2\> independently and validate its own configuration before adding it. If it is reached through \<TEST_HOST_1\>, add this block to the test inventory and pin its verified host key:

| Configuration Parameter | Placeholder/Value | Description |
|-------------------------|-------------------|-------------|
| **Host** | \<TEST_HOST_2\> | Target host alias |
| **HostName** | \<PRIVATE_IP\> | Target private IP address |
| **Port** | \<TARGET_SSH_PORT\> | Target SSH connection port |
| **ProxyJump** | \<TEST_HOST_1\> | Jump host alias |
| **HostKeyAlias** | \<TEST_HOST_2\> | Alias for SSH host key lookup |

Set DEPLOY_HOSTS to \<TEST_HOST_1\> \<TEST_HOST_2\> only after both are ready, then repeat preview_test and deploy_test. Confirm forwarding and authentication work through the jump host.

For production, prepare every target for system Python and external configuration; configure production-scoped variables and pinned host keys; merge the validated changes into main (or the configured default branch) through the normal review process. Require build/test, then preview_prod, then deploy_prod. Start with one production unit, verify a complete cycle, and expand gradually. Never copy a test unit’s real configuration onto production units.

## **15.10 Rollback and recovery**

The described deployment uses in-place rsync and creates no automatic release directories. Prefer an auditable revert on the relevant branch, followed by build/test, preview and redeployment:

| XX-user@XX-0X:\~$git switch test-branch XX-user@XX-0X:\~$git pull --ff-only origin test-branch XX-user@XX-0X:\~$git revert \<BAD_COMMIT_SHA\> XX-user@XX-0X:\~$git push origin test-branch |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

For production, revert through the approved production review workflow. For emergency local recovery, stop conflicting jobs, restore the protected known-good script backup, validate it against the current configuration and interpreter, then reconcile GitLab. Do not blindly restore pre-migration scripts that require legacy configuration. Because rsync does not delete files, obsolete or newly introduced files may require separate reviewed removal.

## **15.11 Routine code updates from laptop to production**

Use this sequence after the initial GitLab configuration in Sections [15.1](#15.1-back-up-and-prepare-one-test-unit)–[15.10](#bookmark=id.6qsptitdxs3y) is working. Edit on the laptop, validate on test-branch, then merge into main and deploy to production. Clone only once. Replace angle-bracket placeholders with approved values.

### **15.11.1 Clone the project on the laptop once**

XX-user@XX-0X:\~$git clone "\<GITLAB_CLONE_URL\>" raspi

XX-user@XX-0X:\~$cd raspi

Obtain the clone URL from the GitLab project. For later updates, open a terminal in the existing local raspi repository instead of cloning again.

### **15.11.2 Update the local test branch before editing**

XX-user@XX-0X:\~$git status

XX-user@XX-0X:\~$git fetch origin

XX-user@XX-0X:\~$git switch test-branch

XX-user@XX-0X:\~$git pull --ff-only origin test-branch

Start with a clean working tree. Preserve any existing uncommitted work before switching branches.

### **15.11.3 Edit the application scripts on the laptop**

Edit files under manapi/scripts/. Use canonical names without download suffixes such as (2) or (3). Keep real info.txt and manapi.env files outside Git on each RPi.

The current operational set contains pythonDaytime.py, pythonNight.py, pythonMonitor.py, pythonNotify.py, pythonvideoFunctions.py and check_manapi_config.py. Rename downloaded files to these exact names. Maintain test_manapi_scripts.py, test_retention.py and test_workflows.py at the repository root when those tests are part of the approved release; the six operational files do not supply them. Preserve picam/ and the pipeline.

### **15.11.4 Validate and inspect the changes from the repository root**

XX-user@XX-0X:\~$python3 -m py_compile manapi/scripts/\*.py

XX-user@XX-0X:\~$python3 -m pytest -q test_manapi_scripts.py test_retention.py test_workflows.py

XX-user@XX-0X:\~$git diff --check

XX-user@XX-0X:\~$git diff --stat

XX-user@XX-0X:\~$git diff

Run the command only when all three named test files are present in the repository. A missing file is a release-check failure, not permission to silently omit its tests. Install pytest in the laptop/CI environment as needed. Simulate external operations; passing tests does not prove live capture, transfer, email or shutdown. Review the complete diff.

If the GitLab test job explicitly names only test_manapi_scripts.py, update its command to include all three test files. Keep the tests out of cron. Repository checks also require the existing picam/ files and .gitlab-ci.yml; do not remove those checks merely because an update archive omits those files.

Temperature-test troubleshooting: if test_job remains at 9/10 tests, run the extreme-temperature test separately using the command below. In test_measure_cpu_temp_extreme_shutdown, simulate 95°C with subprocess.check_output returning "temp=95.0'C". A simulated reading of 87°C or exactly 90°C does not exceed the current 90°C threshold, so the monitoring loop continues.

XX-user@XX-0X:\~$python3 -m pytest test_manapi_scripts.py::test_measure_cpu_temp_extreme_shutdown -vv -s --tb=long

Path os.sync() with a no-op and time.sleep() with an AssertionError guard so the test neither flushes the runner’s disks nor silently repeats the monitoring loop. Keep subprocess.run and email delivery mocked. If the guard fails, inspect the temperature value, imported module and shutdown result; do not add an unconditional break to production code merely to make the test pass. Align any temperature-shutdown test in test_workflows.py with the same threshold.

In the GitLab test_job script, run all three test files and retain the JUnit report. The diagnostic option below prints stack traces after 30 seconds; it does not terminate a hanging test. These tests simulate shutdown and notifications and do not validate real hardware or email delivery.

XX-user@XX-0X:\~$python -m pytest test_manapi_scripts.py test_retention.py test_workflows.py -v --tb=short --junitxml=test-results.xml -o faulthandler_timeout=30

### **15.11.5 Commit and push to test-branch**

Stage the six intended application files explicitly. Stage test or pipeline changes separately after reviewing them. Keep configuration, images, videos, logs and persistent runtime state out of Git.

XX-user@XX-0X:\~$git add manapi/scripts/pythonDaytime.py manapi/scripts/pythonNight.py \\\
manapi/scripts/pythonMonitor.py manapi/scripts/pythonNotify.py \\\
manapi/scripts/pythonvideoFunctions.py manapi/scripts/check_manapi_config.py

XX-user@XX-0X:\~$git diff --cached --check

XX-user@XX-0X:\~$git diff --cached

XX-user@XX-0X:\~$git commit -m "Update MANApi monitoring, logging and verified workflows"

XX-user@XX-0X:\~$git push origin test-branch

The push starts the test pipeline; it does not itself deploy the code.

### **15.11.6 Preview and deploy to the test RPi in GitLab**

Open Build → Pipelines and select the test-branch pipeline for the recorded commit. Wait for build_job and test_job to pass. Run preview_test manually; verify the selected targets, commit and rsync file list. Then run deploy_test from the same pipeline. Leave optional job variables empty unless an intentional override is required. A Blocked pipeline may simply be waiting for a manual job.

### **15.11.7 Verify the deployed test RPi**

XX-user@XX-0X:\~$ssh \<TEST_HOST_1\>

Connect as the operational user. The commands below assume the installation is under that user’s home directory; use the configured APP_PATH if different.

XX-user@XX-0X:\~$cd "$HOME/raspi"

XX-user@XX-0X:\~$/usr/bin/python3 manapi/scripts/check_manapi_config.py

XX-user@XX-0X:\~$/usr/bin/python3 -m py_compile manapi/scripts/\*.py

XX-user@XX-0X:\~$crontab -l

Run controlled tests outside scheduled acquisition with no competing camera process. For a short test, temporarily set VideoDuration = 20 in info.txt and keep that setting through night processing of the test video. Restore the production duration only after the test data have been accounted for; see [section 10](#10.-crontab).

XX-user@XX-0X:\~$/usr/bin/python3 manapi/scripts/pythonDaytime.py

For the cleanup update, back up test data before a night test: successful processing and verified delivery can delete local files.

XX-user@XX-0X:\~$/usr/bin/python3 manapi/scripts/pythonNight.py

Check remote products and retained files after a failed transfer. Stop the old monitor, verify its exit, and restart the updated pythonMonitor.py once using the established launch procedure. Confirm fresh temperature and CPU/RAM entries, annual-archive behaviour and a received morning email with PNG and WAN-IP status. Resolve the inactive disk-alert worker described in [section 16.3](#bookmark=id.dwoe7qdhme54) before claiming automatic disk protection. Complete a full operating cycle before production promotion.

XX-user@XX-0X:\~$exit

### **15.11.8 Merge validated code into main in GitLab**

Create a Merge Request with source test-branch and target main. Review the complete diff and merge only after the test-unit checks pass. Keep test-branch: do not select Delete source branch. Any additional changes or conflict resolutions require validation before production deployment. Use the normal project review process rather than pushing directly to main.

### **15.11.9 Preview and deploy to production in GitLab**

Open the main pipeline created by the merge. Wait for build_job and test_job to pass, run preview_prod and inspect the exact production targets and file list, then run deploy_prod from that pipeline. Production targets are controlled by the production-scoped DEPLOY_HOSTS. Begin with the intended limited rollout and expand after validation. Repeat the Pi checks in step 7 on the deployed units, including the monitor restart when its code changes. Each unit retains its own external configuration.

### **15.11.10 Refresh the laptop checkout for the next update**

XX-user@XX-0X:\~$git fetch origin

XX-user@XX-0X:\~$git switch main

XX-user@XX-0X:\~$git pull --ff-only origin main

XX-user@XX-0X:\~$git switch test-branch

XX-user@XX-0X:\~$git pull --ff-only origin test-branch

XX-user@XX-0X:\~$git status

These commands refresh both local branches from GitLab; they do not merge main into test-branch. If main contains additional changes needed for the next update, integrate them through the project review workflow and retest. Repeat from [section 15.11.3](#bookmark=id.5a51a3uoiqrt).

## **15.12 GitLab and GitHub synchronisation**

Keep GitLab authoritative for commits and deployment. If GitHub is the public mirror, publish only approved, sanitised code and history. Mirroring is separate from Pi deployment and does not transfer GitLab CI variables or station configuration.

For an existing GitLab push mirror, open Settings → Repository → Mirroring repositories and verify the approved GitHub destination, Push direction, restricted authentication and selected branches. Do not create a second mirror or a reverse mirror without reviewing the existing arrangement. Push development changes to GitLab, then check mirror status after the update.

Check the approved branch on both services from the laptop. Matching hashes show the same branch tip; they do not establish that the Pis were deployed. Keep credentials out of remote URLs and command output.

XX-user@XX-0X:\~$git ls-remote origin refs/heads/main\ XX-user@XX-0X:\~$git ls-remote "\<GITHUB_REPOSITORY_URL\>" refs/heads/main

If the mirror fails or diverges, inspect its reported error and reconcile the commits through the normal review process. Do not use an automatic force push to hide divergence. See GitLab’s push-mirroring documentation in [section 20](#20.-references).

# **16. Operational Code on RPi**

MANApi normally records 10-minute videos at 7.5 fps and 1,920 × 1,080 pixels. pythonDaytime.py records video and generates and uploads snapshot and timex products. The night workflow generates standard-deviation and timestack products and verifies delivery before deleting eligible local files. Scheduling remains controlled by the operational user’s crontab.

## **16.1 pythonDaytime.py**

pythonDaytime.py follows the steps below, summarised in Figure 9.

* Load configuration and acquire the workflow lock.
* Check the camera; attempt the morning report in its UTC window.
* Record to .h264.recording; promote a successful non-empty file.
* Validate the selected video and generate: snapshot and timex.
* Transfer the camera tree and compare remote checksums.
* Retain daytime image/video files; clean only verified log archives.

![image11](images/image11.png)

Figure 9. Daytime sequence: capture, validate, generate products, upload and compare; retain local image/video files for night processing.

## **16.2 pythonNight.py**

pythonNight.py follows the steps below summarised in Figure 10.

* Acquire the workflow lock and list retained videos.
* Validate each input and generate its required products.
* Collect successful batches; retain failures for investigation.
* Transfer products, the noon video copy and pending log archives.
* Compare remote checksums; retain data if differences remain.
* Delete only unchanged, completed batches and verified archives.

![image12](images/image12.png)

Figure 10. Revised night-time sequence: validate input → generate and validate products → upload → compare remote checksums → delete only unchanged files in completed batches. Retain failed or incomplete inputs for investigation and retry.

## **16.3 Monitoring and notifications**

pythonMonitor.py starts two threads: CPU temperature and CPU/RAM monitoring. Temperature is sampled once per minute; CPU utilisation is averaged over a 60-second interval, with RAM sampled afterwards.

The morning email reports free space.

Temperature warnings occur above 75°C. With max_temp = 90, shutdown is attempted only when temperature \> 90°C, even if notification fails. Exactly 90°C does not trigger shutdown. These are configured software thresholds, not hardware operating-temperature recommendations. Validate the approved shutdown permissions separately: command availability alone does not prove authorisation for the actual shutdown action. Do not test shutdown on an operating station during acquisition.

To check installed dependencies and runtime directories on the Pi, run /usr/bin/python3 manapi/scripts/check_manapi_config.py --runtime from the repository root. Add --send-test-email only when intentionally testing email delivery.

## **16.4 Log files and annual archives**

Active log files are stored within \<MANAPI_DIR_LOCAL\>/scripts/logs/. Standard log files include:

* LOG-\<CAMERA\>.log, ERROR-\<CAMERA\>.log, TEMPERATURE-\<CAMERA\>.log, and SYSTEM-\<CAMERA\>.log.
* MAIL-\<CAMERA\>.log (records successful email dispatch).
* MAIL-\<STATION\>.log (supported for backwards compatibility in legacy archiving).

File names are case-sensitive. Examples throughout this manual assume the path $HOME/raspi/manapi.

The toolAddLog() function prepends a YYYY-MM-DD HH:MM:SS | timestamp if one is not already present. LOG and WARNING entries write only to local logs, whereas ERROR entries write to the log file and subsequently attempt an email notification. Because log entry occurs prior to SMTP dispatch, an unhandled email exception may interrupt execution after the local error has been written.

To inspect the active temperature log for a specific camera (e.g., 01 without the c prefix), define the environment variables and target directory:

XX-user@XX-0X:\~$CAMERA="01"\ XX-user@XX-0X:\~$LOG_DIR="$HOME/raspi/manapi/scripts/logs"

toolAddLog() preserves an existing leading YYYY-MM-DD HH:MM:SS | timestamp or adds one. ERROR writes to its log and then attempts email; LOG and WARNING do not send email. Log writing occurs before SMTP, so an email exception can still terminate the caller after the local error has been recorded.

View the active temperature log, using the configured camera identifier (for example 01, without an extra c prefix):

XX-user@XX-0X:\~$CAMERA="01"\ XX-user@XX-0X:\~$LOG_DIR="$HOME/raspi/manapi/scripts/logs"\ XX-user@XX-0X:\~$cat "$LOG_DIR/TEMPERATURE-${CAMERA}.log"\
XX-user@XX-0X:\~$tail -n 20 "$LOG_DIR/TEMPERATURE-${CAMERA}.log"\ XX-user@XX-0X:\~$tail -F "$LOG_DIR/TEMPERATURE-${CAMERA}.log"

## **16.5 Morning status email and monitoring plot**

detect() attempts the morning report only when invoked during the 08:00 UTC hour. Confirm the RPi clock with date -u. A successful camera check gives the subject \[\<SITE\> \<CAMERA\>\] Daily status --- MANApi Ok; a failed check is identified in the subject. “MANApi Ok” describes the camera health-check result, not proof that recording, product generation or delivery for that day has completed.

The body contains site, station and camera identity, UTC report time, camera health, uptime, free space in percent and GB, the latest logged CPU temperature and the maximum available temperature in the preceding 24 hours.

The WAN IP is requested using a bounded lookup and shown as IP WAN: \<address\>. The monitoring PNG is embedded in the HTML body and also provided as a downloadable attachment. Plain-text email remains available.

plot_temperature_and_system() reads valid available active/pending local temperature and CPU/RAM samples from the last 14 days.

# **17. Streaming**

To view the live stream, first allow TCP port 8554 from the trusted management subnet, as described in [section 6.2.3](#bookmark=id.338re22ic93j). Remove the temporary firewall rule when streaming is complete.

Start the server-side stream from the picam directory:

| XX-user@XX-0X:\~$./start_stream.sh |
|------------------------------------|

On the client computer, run \<CLIENT_STREAM_SCRIPT\> for the required RPi. Allow approximately 20 seconds for the stream to start.

For more information, see the streaming [documentation](https://www.raspberrypi.com/documentation/computers/camera_software.html#stream-video-over-a-network-with-rpicam-apps).

If MANApi is recording a video, wait for the recording to finish or stop it safely before starting the stream.

# **18. Troubleshooting**

## **18.1 Gmail Authentication Errors**

If email notifications fail with SMTPAuthenticationError: 535-5.7.8 Username and Password not accepted, complete the following checks:

The current sender uses smtp.gmail.com with SMTP over TLS on port 465 and password authentication. Configure an account permitted to use an application password under the organisation’s policy and Google’s account requirements. OAuth is not implemented in this release. Check account eligibility, the protected MANAPI_MAIL_PASS value and network access. Never include the password in diagnostic output. Google guidance: https://support.google.com/accounts/answer/185833.

## **18.2 Configuration or import failure**

Run the validator as the operational user with /usr/bin/python3. For ModuleNotFoundError, verify the apt package and repeat the import check with that interpreter. For configuration errors, check \~/.config/manapi/, ownership, mode 700/600, \[MANAPI\], all required keys, unquoted INI values and trailing directory slashes. Remove duplicated legacy identity/mail keys from info.txt. Email alerts may be unavailable when private configuration cannot be loaded; inspect stderr and local logs.

## **18.3 GitLab deployment errors**

Wrong jobs or automatic deployment: confirm the reviewed .gitlab-ci.yml is committed, including its leading dot. Missing variables: check protected-branch eligibility, variable type and the exact environment scope. Missing inventory alias: add the trusted pinned key or remove an unused inventory block.

Key loading/libcrypto error: check File-variable handling, complete unencrypted OpenSSH key contents, Unix line endings and final newline. Permission denied: check the account, authorised public key and whether SSH requires an interactive second factor. No route to host: check the runner’s route, HostName, port, firewall and ProxyJump. Do not troubleshoot by disabling host-key verification.

## **18.4 Capture duration and local configuration after deployment**

For a recording that ends immediately, inspect the rpicam-vid error output. Use integer seconds in VideoDuration, such as 20 or 600. A temporary .h264.recording filename requires an explicit H.264 format with the tested libav backend. Keep authoritative info.txt and manapi.env under \~/.config/manapi/.

Run this isolated 20-second camera diagnostic between scheduled captures, only when no competing camera process is running. It writes to a unique test directory, prints the exit code and retains the camera output. It does not run MANApi product generation, upload or cleanup.

XX-user@XX-0X:\~$TEST_DIR=$(mktemp -d "$HOME/manapi-camera-test-XXXXXX")\ XX-user@XX-0X:\~$rpicam-vid --nopreview --codec libav --libav-format h264 \\\
--width 1920 --height 1080 --framerate 7.5 \\\
-t 20000 -o "$TEST_DIR/test.h264.recording" \\\ \>"$TEST_DIR/camera.log" 2\>&1\
XX-user@XX-0X:\~$printf "Recording exit code: %s\\n" "$?"\
XX-user@XX-0X:\~$cat "$TEST_DIR/camera.log"

Exit code 0 with “reached timeout” is the normal completion of a timed camera test. Use the station’s configured dimensions and frame rate if different.

## **18.5 Empty monitoring logs or no-data plots**

An attached image stating “No valid local samples” means email image delivery worked but the reader found no valid recent records. First distinguish an absent monitor, stale/empty files, annual archive migration, incorrect camera identifiers and malformed timestamps. Run these checks as the operational user:

XX-user@XX-0X:\~$CAMERA="01"\ XX-user@XX-0X:\~$LOG_DIR="$HOME/raspi/manapi/scripts/logs"\ XX-user@XX-0X:\~$date -u\
XX-user@XX-0X:\~$pgrep -af "pythonMonitor.py|temperature.py"\ XX-user@XX-0X:\~$tail -n 5 "$LOG_DIR/TEMPERATURE-${CAMERA}.log"\
XX-user@XX-0X:\~$tail -n 5 "$LOG_DIR/SYSTEM-${CAMERA}.log"

No matching process and empty logs suggest monitoring is not running. If a process exists, inspect its output and timestamps before starting another. During a controlled test with no existing monitor, run the command below in the foreground for at least 90 seconds; check both logs from a second terminal and retain any traceback. Afterwards request a stop with Ctrl+C and verify that the process exits. If worker threads remain, terminate only the identified test-monitor PID with kill -TERM \<MONITOR_PID\>, then restore the established startup method.

XX-user@XX-0X:\~$cd "$HOME/raspi"\
XX-user@XX-0X:\~$/usr/bin/python3 -u manapi/scripts/pythonMonitor.py

Fresh log lines with an empty plot require checking the configured root, exact camera identifier, UTC clock and parser-compatible log format. Older archives may already be in the remote dated logs/ directory. Deleting .annual state does not restart monitoring or recreate missing readings.

# **19. Final Commissioning Checklist**

Complete every applicable check and record the evidence or the location of the relevant log or configuration record. Do not place the unit into service until all critical checks pass and any non-applicable item is justified.

## **Documentation and Site Record**

|  | Check | Evidence or record |
|--|-------|--------------------|
| ☐ | The document version and revision date used for installation are recorded. |  |
| ☐ | The exact hardware models, serial numbers, RPi OS image, MANApi release or commit and package versions are recorded. |  |
| ☐ | Every placeholder has been replaced with an approved station-specific value. |  |
| ☐ | The station ID, camera ID, hostname, IP address and physical asset labels agree. |  |
| ☐ | Credentials, private keys and TOTP recovery codes are stored in the approved access-controlled system. |  |

## **Operating System and Accounts**

|  | Check | Evidence or record |
|--|-------|--------------------|
| ☐ | The installed RPi OS edition, architecture and release match the approved tested matrix. |  |
| ☐ | The hostname is unique and the operating system reports UTC with NTP synchronised. |  |
| ☐ | The administrative account can perform approved sudo tasks and has a tested recovery route. |  |
| ☐ | The operational user is outside the sudo group, belongs only to required device groups, and has only the separately approved emergency-shutdown authorisation. |  |
| ☐ | Security updates have been applied, any required reboot completed and the unit retested. |  |
| ☐ | A cloned unit has a unique machine identity, SSH host keys, hostname, IP address and TOTP secret. |  |

## **Network and Security**

|  | Check | Evidence or record |
|--|-------|--------------------|
| ☐ | The static IP address, prefix, gateway and DNS settings match the reserved network record and do not conflict with another device. |  |
| ☐ | The RPi reaches the gateway, resolves DNS names and reaches the approved data server. |  |
| ☐ | The SSH host-key fingerprint has been independently verified and recorded. |  |
| ☐ | Human SSH authentication and the separately approved unattended deployment route have each been tested from the intended source. |  |
| ☐ | Root SSH login is disabled and the final password-authentication policy matches organisational requirements. |  |
| ☐ | UFW is active, permits only required sources and services, and does not expose TCP port 8554 after streaming tests. |  |
| ☐ | Fail2ban is active for the actual SSH port; Zabbix is active and registered only if the station uses it. |  |

## **Camera and Software**

|  | Check | Evidence or record |
|--|-------|--------------------|
| ☐ | The camera appears in rpicam-hello --list-cameras and the five-second headless camera test completes without an error. |  |
| ☐ | Focus, aperture, field of view, image orientation and enclosure window cleanliness are acceptable. |  |
| ☐ | The deployed MANApi commit is recorded from the release/pipeline, with deployed script checksums checked where required. |  |
| ☐ | All required apt packages are installed and the /usr/bin/python3 import test passes. |  |
| ☐ | Both external configuration files are station-specific, correctly owned and protected; the plain and --runtime validator checks pass without revealing credentials. |  |
| ☐ | The operational account can write to required image, video and log directories and adequate free space is available. |  |

## **End-to-End Operational Tests**

|  | Check | Evidence or record |
|--|-------|--------------------|
| ☐ | Each acquisition/processing script has been run manually before enabling its scheduled job. |  |
| ☐ | A daytime run creates a correctly named video, snapshot image and timex image with the expected dimensions and UTC timestamps. |  |
| ☐ | A test product is uploaded to the approved server directory and can be read by the intended downstream process. |  |
| ☐ | Night processing produces readable variance and timestack outputs with verified axes and filenames. The retained noon video reaches the expected remote directory. Cleanup removes only completed, unchanged batches after remote comparison. |  |
| ☐ | Logs contain timestamps, product names, elapsed processing time, transferred file counts and checksum results. Both monitoring streams remain fresh. A controlled ERROR notification arrives and creates a camera-specific MAIL acceptance entry. |  |
| ☐ | After reboot, exactly one intended monitor starts and both streams remain fresh. The morning email arrives with a PNG and WAN-IP status. Disk alerts are separately wired, tested and documented before that capability is accepted. |  |
| ☐ | The UPS power-failure test produces the required notification and controlled shutdown/recovery behaviour (Optional). |  |
| ☐ | At least one complete daylight and night-time operating cycle has been completed, producing all expected products without unexplained errors. |  |

## **GitLab-managed units**

|  | Check | Evidence or record |
|--|-------|--------------------|
| ☐ | Protected test/production branches and correctly scoped CI/CD variables are configured; host aliases and pinned keys agree. |  |
| ☐ | The deployed generic pipeline provides manual preview/apply, excludes real configuration and data, and omits rsync --delete. |  |
| ☐ | Build/test, preview and deployment succeeded for the recorded revision and target list; post-deployment checks passed. |  |
| ☐ | A protected pre-update backup and a compatible rollback route exist; running monitor code and the deployed files are consistent. |  |

# **20. References**

Black, D. and Halchenko, Y.O. (2023) _jail.conf(5): Configuration for the fail2ban server_. Fail2ban 1.0.2-2, Debian Bookworm. Available at: https://manpages.debian.org/bookworm/fail2ban/jail.conf.5.en.html (Accessed: 10 February 2026).

GitLab (n.d.) _CI/CD variables_. Available at: https://docs.gitlab.com/ci/variables/ (Accessed: 26 February 2026).

GitLab (n.d.) _Push mirroring_. Available at: https://docs.gitlab.com/user/project/repository/mirror/push/ (Accessed: 15 November 2025).

Jones, D. (2017) _Picamera 1.13 documentation_. Release 1.13. Available at: https://picamera.readthedocs.io/en/release-1.13/index.html (Accessed: 22 October 2024).

King, P. (ed.) (2020) _The Official Raspberry Pi Camera Guide_. Raspberry Pi Trading Ltd. Available at: https://www.mclibre.org/descargar/docs/revistas/magpi-books/raspberry-pi-camera-guide-en-2020-04.pdf (Accessed: 12 October 2024).

Raj, S. (2024) ‘Here’s How You Can Clone Raspberry Pi SD Card on Windows, Linux and macOS’, _Beebom_. Available at: [https://beebom.com/how-clone-raspberry-pi-sd-card-windows-linux-macos/](https://beebom.com/how-clone-raspberry-pi-sd-card-windows-linux-macos/?utm_source=chatgpt.com) (Accessed: 15 November 2024).

Random Nerd Tutorials (n.d.) _Video Streaming with Raspberry Pi Camera_. Available at: https://randomnerdtutorials.com/video-streaming-with-raspberry-pi-camera/ (Accessed: 15 November 2024).

Raspberry Pi Foundation (n.d.) _Getting started with the Camera Module_. Available at: https://projects.raspberrypi.org/en/projects/getting-started-with-picamera/0 (Accessed: 15 November 2024).

Raspberry Pi Ltd (n.d.a) _Camera Module software and installation_. Available at: https://www.raspberrypi.com/documentation/accessories/camera-software.html (Accessed: 12 January 2024).

Raspberry Pi Ltd (n.d.b) _config.txt_. Available at: https://www.raspberrypi.com/documentation/computers/config_txt.html (Accessed: 10 November 2026).

Raspberry Pi Ltd (n.d.c) _Raspberry Pi OS_. Available at: https://www.raspberrypi.com/documentation/computers/os.html (Accessed: 10 October 2024).

The Robotics Back-End (no date) Raspberry Pi – Take a Picture With the Pi Camera Module. Available at: https://roboticsbackend.com/raspberry-pi-camera-take-picture/ (Accessed: 5 October 2024).

Rosebrock, A. (2015) ‘Increasing Raspberry Pi FPS with Python and OpenCV’, _PyImageSearch_, 28 December. Available at: https://pyimagesearch.com/2015/12/28/increasing-raspberry-pi-fps-with-python-and-opencv/ (Accessed: 12 August 2024).

Stringari, C.E. (n.d.) _Picoastal_ \[source code repository\]. ElsevierSoftwareX archive (SOFTX-D-21-00188), GitHub. Available at: https://github.com/ElsevierSoftwareX/SOFTX-D-21-00188 (Accessed: 15 November 2024).

Stringari, C.E. and Power, H.E. (2022) Picoastal: A low-cost coastal video monitoring system, _SoftwareX_, 18, article 101073. https://doi.org/10.1016/j.softx.2022.101073.

\[image1\]: images/image1.png\
\[image2\]: images/image2.png\
\[image3\]: images/image3.png\
\[image4\]: images/image4.png\
\[image5\]: images/image5.png\
\[image6\]: images/image6.png\
\[image7\]: images/image7.png\
\[image8\]: images/image8.png\
\[image9\]: images/image9.png\
\[image10\]: images/image10.png\
\[image11\]: images/image11.png\
\[image12\]: images/image12.png