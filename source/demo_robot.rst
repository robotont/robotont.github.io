.. _demos_on_robotont:

##################
Demos on Robotont
##################

Before running the demos it is necessary to get acquainted with the setup section of the documentation.
Make sure you check:

* :ref:`setup_robot_pc`
* :ref:`connecting_remotely`

.. hint::

   Before installing any packages from apt, make sure existing packages are up-to-date:

   .. code-block:: bash

      sudo apt update && sudo apt upgrade -y

Check the prerequisites for the jazzy demos repository before you start: 

.. toctree::
   :maxdepth: 1

   demos_robot/demos_prerequisites

Available demos:

.. toctree::
   :maxdepth: 1

   demos_robot/2d_mapping_and_localization
   demos_robot/3d_mapping
   demos_robot/ar_maze
   demos_robot/ar_steering
   demos_robot/ar_follow_the_leader
   demos_robot/ar_navigate