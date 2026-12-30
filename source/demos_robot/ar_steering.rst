############
AR Steering
############

This demo lets you steer Robotont using ArUco markers. The marker detection is done on your **PC**, while the commands are sent to either a **simulated** or a **real robot**.

Prerequisites
~~~~~~~~~~~~~

You can find the installation instructions in the :ref:`Prerequisites <demos_prerequisites>` chapter.

Make sure you have completed the steps below:

* :ref:`Downloading jazzy demos repository <downloading_jazzy_demos>`
* :ref:`Installing dependencies <installing_dependencies>`
* :ref:`Camera calibration for PC <camera_calibration_pc>`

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

* ``sim.launch.py`` runs a simulation locally in ``rviz``, the ROS 2 visualization tool.
* ``irl.launch.py`` runs the demo on a physical robot by sending commands on a particular topic.

Both launch files declare the following parameters, which you can override from the command line:

================= ============ ==========================================
Parameter         Default      Description
================= ============ ==========================================
``marker_id``     ``0``        ID of the AR marker to detect
``cmd_vel_topic`` ``/cmd_vel`` Topic the velocity commands are published to
================= ============ ==========================================

Run the local simulation:

.. code-block:: bash

    ros2 launch demo_ar_steering sim.launch.py \
    marker_id:=<id> cmd_vel_topic:=<topic>

To send commands to a physical robot, both devices must be on the same network:

.. code-block:: bash

    ros2 launch demo_ar_steering irl.launch.py \
    marker_id:=<id> cmd_vel_topic:=<topic>