### 1: Workstation Setup
*   Follow [Workstation Setup](https://support.rethinkrobotics.com/support/solutions/articles/80000980134).

### 2: Install Sawyer with Gazebo
*   Follow [Gazebo Tutorial](https://support.rethinkrobotics.com/support/solutions/articles/80000980381-gazebo-tutorial), while keep in mind the following:
    *   Before you clone `sawyer_simulator`, you can use my branch, that is:
    *   Instead of running:
        ```bash
        git clone https://github.com/RethinkRobotics/sawyer_simulator.git -b noetic_devel
        ```
    *   Run the following instead:
        ```bash
        git clone https://github.com/Mengyang-Liu6666/sawyer_simulator.git
        ```

        This branch includes the changes addressed in [issue #52](https://github.com/RethinkRobotics/sawyer_simulator/pull/52).

    *   Then select (s)kip after running `wstool update`.

### 3: Python version ambiguity issue
*   Install a package to solve the ambiguity of python version:
    ```bash
    sudo apt install python-is-python3 -y
    ```
*   After this, you should be able to run the pick-and-place demo successfully.

### 4: Windows users
*   Installing it on a Linux virtual machine is recommended.
*   Follow [this guide](https://learn.microsoft.com/en-us/windows/wsl/tutorials/gui-apps) to install Windows Subsystem for Linux (WSL) 2.

### 5: Misc
*   If you find any issues, don't hesitate to reach out to me on GitHub or by sending an email to (19ml49@queensu.ca).
*   Last updated: Nov.30 2023
