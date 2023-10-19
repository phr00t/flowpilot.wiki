<h1>How to make an LG G8 Flow Pilot Device - phr00t/flowpilot GitHub Wiki</h1>
<li>
<p>Get an LG G8. It doesn't have to be pretty. Mine had a cracked screen. Ideally you find one with a cracked back for cheap, as you'll be removing the back anyway.</p>
</li>
<li>
<p>Unlock and root the LG G8: <a href="[https://forum.xda-developers.com/t/guide-lg-g8-g8x-v50-bootloader-unlock-and-magisk-root-using-firehose.4221793/](view-source:https://forum.xda-developers.com/t/guide-lg-g8-g8x-v50-bootloader-unlock-and-magisk-root-using-firehose.4221793/)" rel="nofollow ugc">https://forum.xda-developers.com/t/guide-lg-g8-g8x-v50-bootloader-unlock-and-magisk-root-using-firehose.4221793/</a> It is long, but if you follow the instructions carefully, you will only need to do this once. You might be able to root easier by installing the Magisk APK via Lineage's Recovery mode (which I think you can just select it as an "apply update" via sideloading).</p>
</li>
<li>
<p>Install TWRP, which will help you with the next step: <a href="[https://unofficialtwrp.com/lg-g8-root-twrp/](view-source:https://unofficialtwrp.com/lg-g8-root-twrp/)" rel="nofollow ugc">https://unofficialtwrp.com/lg-g8-root-twrp/</a> I didn't do any of the Nandroid backups or "verify opt" stuff... you just need TWRP 3.3.1.</p>
</li>
<li>
<p>Install Lineage 20 on it and root it again: <a href="[https://forum.xda-developers.com/t/rom-adnroid13-alphalm-unofficial-lineage-20-lg-g8-g820.4578915/](view-source:https://forum.xda-developers.com/t/rom-adnroid13-alphalm-unofficial-lineage-20-lg-g8-g820.4578915/)" rel="nofollow ugc">https://forum.xda-developers.com/t/rom-adnroid13-alphalm-unofficial-lineage-20-lg-g8-g820.4578915/</a> You can use TWRP to install it. Also install Magisk APK to root your Lineage.</p>
</li>
<li>
<p>Follow the Flow Pilot installation wiki here: <a href="[https://github.com/flowdriveai/flowpilot/wiki/Installation](view-source:https://github.com/flowdriveai/flowpilot/wiki/Installation)" rel="nofollow ugc">https://github.com/flowdriveai/flowpilot/wiki/Installation</a> for Android. You can adjust which install script is used (e.g. use mine from my repo). I recommend you fork this repository and have it point to your own repository where you can make your own changes. You can use the official Flow Pilot too, but this fork has things specific for the LG G8 (like built-in intrinsics that work).</p>
</li>
<li>
<p>You will need to do the Camera "F3" hack so the Flow Pilot app can access the wide camera, seen here: <a href="[https://github.com/flowdriveai/flowpilot/wiki/F3-(Experimental)#enable-access-to-wide-angle-cam-for-flowpilot-requires-root](view-source:https://github.com/flowdriveai/flowpilot/wiki/F3-(Experimental)#enable-access-to-wide-angle-cam-for-flowpilot-requires-root)" rel="nofollow ugc">https://github.com/flowdriveai/flowpilot/wiki/F3-(Experimental)#enable-access-to-wide-angle-cam-for-flowpilot-requires-root</a> <strong>WARNING</strong>: this usually stops working after awhile! For a more permanent fix, add a setprop command to /system/etc/init/hw/init.rc "on boot" section to set the property and value desired in the link from this step.</p>
</li>
<li>
<p>Use the Black/Red panda instructions for hooking it up to your car: <a href="[https://github.com/flowdriveai/flowpilot/wiki/Connecting-to-Car](view-source:https://github.com/flowdriveai/flowpilot/wiki/Connecting-to-Car)" rel="nofollow ugc">https://github.com/flowdriveai/flowpilot/wiki/Connecting-to-Car</a> You may not need the RJ45 cable and OBD2 power cable if you have an "all-in-one" mini panda from Mr.one @ <a href="[https://www.aliexpress.us/item/3256804517998226.html](view-source:https://www.aliexpress.us/item/3256804517998226.html)" rel="nofollow ugc">https://www.aliexpress.us/item/3256804517998226.html</a> as it has a 12v out pin (you will need a connector for that @ <a href="[https://www.aliexpress.us/item/3256805177074547.html](view-source:https://www.aliexpress.us/item/3256805177074547.html)" rel="nofollow ugc">https://www.aliexpress.us/item/3256805177074547.html</a>) -- it is the upper corners that provide +12v and ground, closest to the connector tab if I recall correctly. I also recommend getting an OTG cable that has both data AND power ports, so you can find multiple ways to power your device.</p>
</li>
<li>
<p>Ideally, you will remove the battery from the LG G8 and power it directly from the car. Having a battery in the phone isn't ideal as it could pose a fire hazard being in heat and charging constantly. This part is tricky, but basically you need to tear the back off and pull the battery out: <a href="[https://www.youtube.com/watch?v=jXz7NVX_O-A](view-source:https://www.youtube.com/watch?v=jXz7NVX_O-A)" rel="nofollow ugc">https://www.youtube.com/watch?v=jXz7NVX_O-A</a></p>
</li>
<li>
<p>With the battery out, carefully remove the top of the battery that has the connector attached to it. This connector has two big pads that you can solder power lines to like this: <a href="[https://www.youtube.com/watch?v=7f8SliNGeDM](view-source:https://www.youtube.com/watch?v=7f8SliNGeDM)" rel="nofollow ugc">https://www.youtube.com/watch?v=7f8SliNGeDM</a> This video also explains how to power it properly with a diode to keep it "charging" so the battery level doesn't drop.</p>
</li>
<li>
<p>You will need to convert 12v to ~5v from the Mr.one mini panda to power the phone if you remove the battery. I used this guy to do that: <a href="[https://www.amazon.com/gp/product/B07JZ2GQJF/](view-source:https://www.amazon.com/gp/product/B07JZ2GQJF/)" rel="nofollow ugc">https://www.amazon.com/gp/product/B07JZ2GQJF/</a> (I attached my MUR460 diode to this). Make sure you double-check the diode is operational and directed the right way!</p>
</li>
<li>
<p>You also will ideally provide additional cooling for your LG G8, as running advanced driving models can get it toasty. I first reapplied thermal paste to the heat pipe seen in the step 7 video. I then purchased these 12v fans: <a href="[https://www.amazon.com/gp/product/B07JPBMNVL/](view-source:https://www.amazon.com/gp/product/B07JPBMNVL/)" rel="nofollow ugc">https://www.amazon.com/gp/product/B07JPBMNVL/</a> and heatsinks: <a href="[https://www.amazon.com/gp/product/B082RWXFR2/](view-source:https://www.amazon.com/gp/product/B082RWXFR2/)" rel="nofollow ugc">https://www.amazon.com/gp/product/B082RWXFR2/</a> to stick on metal parts on the back. Make sure not to put the fan too close to the cameras and block their view! The little heatsinks didn't seem to block the camera for me when sticking them on the silver-colored metal sections just below the camera. You also want heatsinks along the side silver metal areas. Ideally the fan will be blowing across these heatsinks. Make sure you leave room for the grabby mounting thing below on the opposite side of the cameras.</p>
</li>
<li>
<p>You'll need to mount it on your windshield. I used this with a 3M sticky pad: <a href="[https://www.amazon.com/gp/product/B00BPRLV8M/](view-source:https://www.amazon.com/gp/product/B00BPRLV8M/)" rel="nofollow ugc">https://www.amazon.com/gp/product/B00BPRLV8M/</a> You will also need a phone grabber, which I got from this: <a href="[https://www.amazon.com/gp/product/B09W8KG7K7/](view-source:https://www.amazon.com/gp/product/B09W8KG7K7/)" rel="nofollow ugc">https://www.amazon.com/gp/product/B09W8KG7K7/</a> (the claw part you don't need, I just used that for testing... you just need the spring-loaded phone grabber with the screw connector). You might be able to find the phone grabber separately. Once I had it mounted exactly straight, I used hot glue to reinforce the junctions to make sure it doesn't wiggle out of place.</p>
</li>
<li>
<p>Connect everything up, calibrate and hopefully it works!</p>
</li>
</ol>

![k5vinBO](https://github.com/phr00t/flowpilot/assets/5983470/426a9c6c-72e1-4890-8d05-b7e83a4731af)
![3Ed1BiX](https://github.com/phr00t/flowpilot/assets/5983470/8c1a0934-56a1-4f60-abbb-600feeffb983)

<h3><a href="[#disclaimer](view-source:https://github-wiki-see.page/m/phr00t/flowpilot/wiki/How-to-make-an-LG-G8-Flow-Pilot-Device#disclaimer)" aria-hidden="true" class="anchor" id="disclaimer"></a>Disclaimer</h3>
<p>You will likely need to do lots of tweaking and planning ahead, as this is very involved and lots of things can go wrong. There is no guarantee this will work for you and things could be dangerous, like removing the battery or relying on this device to drive your car. You are taking this risk, just as I took the risk myself. This fork is designed for the LG G8, but also for my Kona EV 2019 without "smart" cruise control, so you may need to make some modifications for it to work with your car (especially if it is a Hyundai with "smart" cruise control).</p>
<h3><a href="[#additional-tips](view-source:https://github-wiki-see.page/m/phr00t/flowpilot/wiki/How-to-make-an-LG-G8-Flow-Pilot-Device#additional-tips)" aria-hidden="true" class="anchor" id="additional-tips"></a>Additional Tips</h3>
<ol>
<li>
<p>You will want your LG G8 to boot right into Flow Pilot when it turns on, which you can have it "reboot" when the "charger" is connect into Lineage (and flow Pilot can be set as your default "Home"). I found this to work for me: <a href="[https://android.stackexchange.com/a/221384](view-source:https://android.stackexchange.com/a/221384)" rel="nofollow ugc">https://android.stackexchange.com/a/221384</a> (specifically creating an rc file with "on charger" then "setprop sys.powerctl reboot,leaving-off-mode-charging" parameters as shown). If you want to cut boot time further, a simple rubber band that holds down the power button works!</p>
</li>
<li>
<p>Using ScreenCam app (<a href="[https://f-droid.org/en/packages/com.orpheusdroid.screenrecorder/](view-source:https://f-droid.org/en/packages/com.orpheusdroid.screenrecorder/)" rel="nofollow ugc">https://f-droid.org/en/packages/com.orpheusdroid.screenrecorder/</a>) to record on-screen videos helps debug model output like lanelines. I also installed the Tile Shorcuts: Quick Settings app to make application launchers in the notification bar, so I could launch things like ScreenCam and droidVNC (<a href="[https://f-droid.org/en/packages/net.christianbeier.droidvnc_ng/](view-source:https://f-droid.org/en/packages/net.christianbeier.droidvnc_ng/)" rel="nofollow ugc">https://f-droid.org/en/packages/net.christianbeier.droidvnc_ng/</a>) to manage the device remotely.</p>
</li>
<li>
<p>I recommend configuring your device to open up adb access via TCP/IP on boot like this: <a href="[https://forum.xda-developers.com/t/how-to-make-adb-listen-to-tcpip-5555-after-reboot.1825359/#post-30031611](view-source:https://forum.xda-developers.com/t/how-to-make-adb-listen-to-tcpip-5555-after-reboot.1825359/#post-30031611)" rel="nofollow ugc">https://forum.xda-developers.com/t/how-to-make-adb-listen-to-tcpip-5555-after-reboot.1825359/#post-30031611</a> It will let you push APKs and get logcats easily from your Flow Pilot device using ADB remotely.</p>
</li>
<li>
<p>If you need intrinsics for your camera and want to know what they are, you can try this app: <a href="[https://github.com/vyi/android-camera-calibration](view-source:https://github.com/vyi/android-camera-calibration)" rel="nofollow ugc">https://github.com/vyi/android-camera-calibration</a></p>
</li>
<li>
<p>Tuning is critical! Some common things you'll need to modify is CAMERA_OFFSET in lane_planner.py (depending on how far to the left or right you mounted your device) and steering bias offset (seen in carstate.py steeringAngleDeg for your car, you may need to +/- that number).</p>
</li>
<li>
<p>Make sure you have "Suspend Execution for Cached Apps" explicitly DISABLED in Developer Settings on your LG G8. You also want all of your apps (Flow Pilot, Termux etc.) battery usage set to Unrestricted. You don't want Android deciding not to run these processes!</p>
</li>
</ol>
</body></html>