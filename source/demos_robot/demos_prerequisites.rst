.. _demos_prerequisites:

#############
Prerequisites
#############

.. _downloading_jazzy_demos:

Downloading jazzy demos repository
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

#. Move to the home directory

    .. code-block:: bash

        cd ~/

#. Clone the git repository with submodules

    .. code-block:: bash

        git clone --recurse-submodules https://github.com/robotont-demos/jazzy_demos.git

.. _installing_dependencies:

Installing dependencies
~~~~~~~~~~~~~~~~~~~~~~~~

#. If this is your first time using ``rosdep`` on this machine, initialize and update it first:

    .. code-block:: bash

        sudo rosdep init && rosdep update

#. Move to the demos workspace

    .. code-block:: bash

        cd ~/jazzy_demos


#. Let ``rosdep`` install the necessary packages:
    
    .. code-block:: bash

        rosdep install --from-paths src --ignore-src -r -y

.. _camera_calibration_pc:

Camera calibration for PC
~~~~~~~~~~~~~~~~~~~~~~~~~

You should now be able to run the ``usb_cam`` node:

.. code-block:: bash

    ros2 run usb_cam usb_cam_node_exe


The first step after installation is to calibrate your camera. For this you need to use a calibration target, which is located is in the ``jazzy_demos/ar_steering/assets`` folder.

#. Start the camera node:

   .. code-block:: bash

       ros2 run usb_cam usb_cam_node_exe

#. In a separate terminal, list the topics and services. Note the names of the ``/image_raw`` and ``/set_camera_info`` namespaces:

   .. code-block:: bash

       # list available topics
       ros2 topic list

       # list available services
       ros2 service list

#. Run the calibration node. If you use your own target, make sure the parameters ``--size`` and ``--square`` match:

   .. code-block:: bash

       ros2 run camera_calibration cameracalibrator \
       --size 8x6 \
       --square 0.108 \
       --ros-args -r image:=<image_raw_topic> \
       -r camera/set_camera_info:=<set_camera_info_service>

#. Move the calibration target until you can press the *calibrate*, *save* and *commit* buttons. Note that saving can freeze your computer for a few minutes.

#. Verify that the calibration file ``~/.ros/camera_info/default_cam.yaml`` has been created.

.. _camera_calibration_robotont:

Camera calibration for Robotont
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The ``ros2_aruco`` package only accepts three-channel images. By default,
the Robotont camera publishes images in the ``YUYV`` format, which does not
contain three color channels. Change the format to ``RGB`` before running
ArUco detection.

.. code-block:: bash

    ros2 topic echo <camera_topic> --no-arr --once 


#. Change the target format to ``rgb`` in the ``robotont_bringup`` package,
   located at ``<path>``:

    .. code-block:: python

        code...
    
#. Restart the support service so the change takes effect:

    .. code-block:: bash

        systemctl restart robotont.service

#. Confirm the change by repeating the check done previously. The ``encoding``
   field should now read ``rgb8``.