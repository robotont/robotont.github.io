############
AR Navigate
############

This demo has Robotont follow ArUco signs placed along a route. Each marker maps to a command. Signs are then placed to route Robotont through a simple logistics mission.

Prerequisites
~~~~~~~~~~~~~

You can find the installation instructions in the :ref:`Prerequisites <demos_prerequisites>` chapter.

Make sure you have completed the steps below for both the robot and PC:

* :ref:`Downloading jazzy demos repository <downloading_jazzy_demos>`
* :ref:`Installing dependencies <installing_dependencies>`
* :ref:`Camera calibration for Robotont <camera_calibration_robotont>`

Setup
~~~~~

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
        --packages-select demo_ar_navigate

#. Don't forget to source newly built packages:

    .. code-block:: bash

        source install/setup.bash

Running the demo
~~~~~~~~~~~~~~~~
The launch file declares the following parameters, which can be overridden from the command line:

=============== ============ ================================================================================================
Parameter       Default      Description
=============== ============ ================================================================================================
``robot_id``    ``0``        Identifier used to construct topic names. This node does not create new topics, only subscribes to existing ones
``marker_size`` ``0.1``      Physical size of the marker in meters, used for distance estimation
=============== ============ ================================================================================================

``TODO`` - description of ``config/params.yaml``?

Start the demo:

.. code-block:: bash

    ros2 launch demo_ar_navigate navigate.launch.py \
    robot_id:=<id> marker_size:=<length>