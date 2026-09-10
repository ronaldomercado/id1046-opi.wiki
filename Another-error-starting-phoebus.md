The result of 

bash phoebus.sh 

is a white window that is not responsive


```
tempuser@hpmu-k16:~/dev/id1046-opi$ bash phoebus.sh 
+ podman run -v=/tmp:/tmp -v=/home/tempuser/.ssh:/root/.ssh -v=/home/tempuser:/home/tempuser -v=/home/tempuser/dev/id1046-opi:/workspace -v=/home/tempuser/dev/id1046-opi/settings.ini:/settings/settings.ini --security-opt=label=type:container_runtime_t -it --pull newer -e DISPLAY -v /tmp/.container.xauth.tempuser:/tmp/.container.xauth.tempuser -e XAUTHORITY=/tmp/.container.xauth.tempuser --net host ghcr.io/epics-containers/ec-phoebus:latest -settings /settings/settings.ini -server 4918 -add-modules=ALL-SYSTEM
2026-09-10 08:58:06 CONFIG [org.phoebus.product] Loading logging configuration from file:/phoebus/phoebus-product/target/lib/core-launcher-5.0.5.jar!/logging.properties
2026-09-10 08:58:06 SEVERE [org.phoebus.framework.preferences] Reading Preferences: Java system property or Environment variable'$(phoebus.folder.name.preference)' is not defined
2026-09-10 08:58:06 SEVERE [org.phoebus.framework.preferences] Reading Preferences: Java system property or Environment variable'$(phoebus.user)' is not defined
2026-09-10 08:58:06 CONFIG [org.phoebus.framework.workbench] phoebus_install is set to /phoebus/phoebus-product/target found from from the framework*.jar archive
2026-09-10 08:58:06 CONFIG [org.phoebus.framework.workbench] folder_name_preference is set to .phoebus found from  default value
2026-09-10 08:58:06 CONFIG [org.phoebus.framework.workbench] user home is set to /root found from $(user.home) system property
2026-09-10 08:58:06 CONFIG [org.phoebus.framework.workbench] phoebus_user folder is set to /root/.phoebus
2026-09-10 08:58:06 INFO [org.phoebus.product] Loading settings from /settings/settings.ini
2026-09-10 08:58:06 INFO [org.phoebus.product] Phoebus (PID 1)
2026-09-10 08:58:06 WARNING [javafx] Unsupported JavaFX configuration: classes were loaded from 'unnamed module @2ef5e5e3'
MESA: error: Failed to query drm device.
glx: failed to create dri3 screen
failed to load driver: iris

(java:1): dbind-WARNING **: 08:58:06.855: Couldn't connect to accessibility bus: Failed to connect to socket /run/user/1000/at-spi/bus: No such file or directory
Gtk-Message: 08:58:06.873: Failed to load module "canberra-gtk-module"
Gtk-Message: 08:58:06.874: Failed to load module "canberra-gtk-module"
2026-09-10 08:58:07 SEVERE [org.phoebus.framework.nls.NLS] org.phoebus.applications.credentialsmanagement.Messages is missing value for 'UnknownError'
2026-09-10 08:58:07 INFO [org.phoebus.channelfinder.ChannelFinderClientImpl] Creating a channelfinder client to : http://localhost:8080/ChannelFinder
2026-09-10 08:58:07 INFO [org.phoebus.applications.display.navigation.DisplayNavigationViewApp] Loading Display Navigation View
2026-09-10 08:58:07 CONFIG [org.phoebus.ui.color.WidgetColorService] Loading named colors from examples:color.def
2026-09-10 08:58:07 WARNING [org.phoebus.ui.application.PhoebusApplication] Cannot load state from /root/.phoebus/memento, no such file
2026-09-10 08:58:08 WARNING [org.phoebus.ui.application.PhoebusApplication] Ignoring launch parameter '-add-modules=ALL-SYSTEM'

```