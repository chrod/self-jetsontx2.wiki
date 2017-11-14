## Getting Started with Intu on the TX2
Intu's "Self" is an AI Middleware, designed to connect cognitive workloads into an application.  Self "embodies" procedural routines, deep learning processes, and logic to enable multi-modal decision making and interaction at the edge.
For more information about Watson-Intu's Self project, see the [Watson-Intu](https://github.com/watson-intu) project repos on github.

<img src="https://avatars0.githubusercontent.com/u/23140100?s=200&v=4" width="150">

This wiki and code repo enable Intu's Self on an NVIDIA Jetson TX2 GPU device, and leverage cloud services as well as edge services.  Self runs in Docker, and can be configured with IBM Watson cloud and edge support.

For general information on the NVIDIA Jetson TX2 and device setup steps, see [Jetson TX2 intro and setup]()

### Set up your hardware:
- Jetson TX2, with network connection (WiFi or Ethernet)
- Monitor (HDMI recommended)
- Storage: >10GB (SSD recommended, see setup steps above)
- Keyboard, Mouse
- Webcam such as one of these: [Logitech C720](https://www.logitech.com/en-us/product/hd-webcam-c270)
- USB sound card, such as [Sabrent USB S/C](https://www.sabrent.com/product/AU-MMSA/usb-external-stereo-3d-sound-adapter-black/) and analog mic, headphones or speaker.  This [August MS315](https://smile.amazon.com/gp/product/B017DHB9AW/ref=oh_aui_search_detailpage?ie=UTF8&psc=1) works well and is cheap.
- USB hub (recommended, for your many USB devices) plugged into the USB 3.0 port (USB micro port)

<img src="http://images.nvidia.com/content/tegra/embedded-systems/images/jetson-tx1-devkit.jpg" width="200">   +   <img src="https://assets.logitech.com/assets/55372/webcam-c270-gallery.png" width="120">   +  <img src="https://images-na.ssl-images-amazon.com/images/I/71yMKM1VW2L._SL1500_.jpg" width="120">   +   <img src="https://www.sabrent.com/uploads/AU-MMSA-Main.jpg" width="120">

### Register for IBM Watson Cloud services (free)
Self can connect to a number of cloud services, and relies on these for interaction, using speech processing and conversational API's.  Visit the [IBM Cloud Catalog](https://console.bluemix.net/catalog/), create an IBM ID, and log in to register your services.

See [[Registering for IBM Watson Cloud Services|Self:-Register-for-IBM-Watson-Cloud-Services]].  Save these service credentials, to be added in the configuration step below.


### Get Self
To run Self on your Jetson TX2, you'll need to build or pull the latest docker image
You can build the Self container from source, or pull the latest image from the public docker repo (below).

#### Pull Self image from docker hub
The Docker images for Self are currently approx 1.7GB and take approx 15 minutes to download from hub.docker.com, even with >100MB connection.

    docker pull openhorizon/cogwerx-aarch64-tx2-self:edge


#### Configure Self for IBM Watson
Configure your instance of Self with your IBM Cloud credentials, by adding them to a bootstrap.json config file.  Any services you don't wish to configure may be left blank (as-is).  With your favorite text editor, edit and save them in the section "m_ServiceConfigs":
    
    mkdir -p /tmp/intu    # or any directory from which you wish to run Self
    curl -o /tmp/intu/bootstrap.json https://raw.githubusercontent.com/chrod/self/edge/etc/shared/bootstrap.json
    vim /tmp/intu/bootstrap.json
    (paste in your service credentials and save bootstrap.json)
    

#### Run the Self docker container
The Self container needs to access your video camera, so you'll have to run it in privileged mode.  You'll also need to expose port 9443 to the host (TX2) to use the webpage UI.  To simplify access to your config files, create a local directory and run the container with a local volume mount from that dir.

    cd /tmp/intu    
    docker run -it --rm --privileged -p 9443:9443 -v $PWD:/configs openhorizon/cogwerx-aarch64-tx2-self:edge /bin/bash -c "ln -s -f /configs/bootstrap.json bin/linux/etc/shared/; bin/linux/run_self.sh"

When Self starts, it will verbally greet you.  You can browse to http://localhost:9443/www/dashboard#/ to see the Self dashboard.  
(substitute your TX2's IP address in place of "localhost" to visit the UI from another computer on LAN)




### To Build Self in Docker from source
Clone this Self repo:

    git clone https://github.com/chrod/self-jetsontx2.git

Build Self docker container image, with "edge" plugins:

    cd self-jetsontx2
    docker build -f Dockerfile.edge -t openhorizon/cogwerx-aarch64-tx2-self:edge .

OR to build the "dev" version, with extras such as vim, jq:

    cd dev
    docker build -f Dockerfile.dev -t openhorizon/cogwerx-aarch64-tx2-self:dev .

optionally, to reduce container image size use experimental docker [--squash](https://github.com/docker/docker-ce/blob/master/components/cli/docs/reference/commandline/build.md) flag while building.

If you are going to compile Self, run the container first and then build Self within the container, using the build script for linux:
 
    docker run -it --privileged -p 9443:9443 openhorizon/cogwerx-aarch64-tx2-self:<version> /bin/bash
    ./scripts/build_linux.sh

Then copy in your IBM Watson service credentials obtained from BlueMix into the config file: ./bin/linux/etc/shared/bootstrap.json, and save the file in place.

#### Run Self from within your dev container

    ./bin/linux/run_self.sh

### Troubleshooting

#### Browsing to http://localhost:9443/www/dashboard#/ doesn't work on the TX2
 
Make sure that port 9443 is exposed in running the Self docker container image (with -p 9443).

#### Camera doesn't work (camera image is a blank or black area)
 
In testing, we have found that 720p webcams work best with Self.  We're working to enable the onboard Jetson camera, as well as high-res 1080p cameras and inexpensive PS3 Eye cams.

If using a webcam, check to see if your camera is showing up as /dev/video1.  If so, try setting the value for "m_CameraDevice" to 1 in bootstrap.json, and re-run self.

#### Sound doesn't work, and errors "couldn't play a *.wav file" are seen in the console
 
It's likely that Self can't find the USB sound card.  Check the alsa config file to see if your sound card is listed correctly.  
    
    arecord -l     

Look for "card #: Device [USB Sound Device]".  That's your card number.  If your card number is something other than 2, you can change your alsa config file and run Self with your custom card number.

    curl -o /tmp/intu/alsa.conf https://raw.githubusercontent.com/chrod/self-jetsontx2/master/alsa.conf
    vim /tmp/intu/alsa.conf

In lines 68 & 69, replace the card number with yours found above, and save the file. 
Now run Self with your new alsa.conf file.

    docker run -it --rm --privileged -p 9443:9443 -v /tmp/intu:/configs openhorizon/cogwerx-aarch64-tx2-self:edge /bin/bash -c "ln -s -f /configs/bootstrap.json bin/linux/etc/shared/; ln -s -f /configs/alsa.conf /usr/share/alsa/alsa.conf; bin/linux/run_self.sh"