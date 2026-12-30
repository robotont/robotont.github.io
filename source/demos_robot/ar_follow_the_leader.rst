#####################
AR Follow the Leader
#####################

This demo makes Robotont follow and keep a certain distance from ArUco markers.
The marker recognition and control logic is done on the robot, while the camera feed is streamed to your PC for visualization.

Prerequisites
~~~~~~~~~~~~~

You can find the installation instructions in the :ref:`Prerequisites <demos_prerequisites>` chapter.

Make sure you have completed the steps below for both the robot and PC:

* :ref:`Downloading jazzy demos repository <downloading_jazzy_demos>`
* :ref:`Installing dependencies <installing_dependencies>`
* :ref:`Camera calibration for Robotont <camera_calibration_robotont>`

Setup
~~~~~~~~~~~~~

.. hint::

   ROS packages installed from apt are only available **in terminals where the ROS environment has been sourced**.
   To use these packages, you must first source the general ROS 2 environment:

   .. code-block:: bash

      source /opt/ros/jazzy/setup.bash

#. Move to the demo repository:

    .. code-block:: bash

        cd ~/jazzy_demos

#. Build the packages:

    .. code-block:: bash

        colcon build \
        --packages-select robotont_simple_simulator robotont_description demo_ar_steering

#. Don't forget to source newly built packages:

    .. code-block:: bash

        source install/setup.bash

Running the demo
~~~~~~~~~~~~~~~~~~

The demo consists of two launch files:

* ``robot.launch.py`` runs on the robot and performs marker detection and following.
* ``pc.launch.py`` runs on the host computer and opens ``rviz`` to visualize the robot's camera feed.

The robot launch file declares the following parameters, which can be overridden from the command line:

=============== ============ ================================================================================================
Parameter       Default      Description
=============== ============ ================================================================================================
``robot_id``    ``0``        Identifier used to construct topic names. This node does not create new topics, only subscribes to existing ones
``marker_id``   ``0``        ID of the ArUco marker to detect
``marker_size`` ``0.0625``   Physical size of the marker in meters, used for distance estimation
=============== ============ ================================================================================================

Start the demo on the **robot**:

.. code-block:: bash

    ros2 launch demo_ar_follow_the_leader robot.launch.py \
    robot_id:=<id> marker_id:=<id> marker_size:=<length>

Start the visualization on **PC**:

.. code-block:: bash

    ros2 launch demo_ar_follow_the_leader pc.launch.py

The visualization requires the robot and the computer to be on the same network. The camera feed topic is preconfigured in ``rviz``, but update ``rtXX`` in the topic name to match your robot's identifier.