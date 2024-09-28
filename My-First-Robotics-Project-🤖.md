Welcome! In this guide, we’ll walk you through setting up your first robotics project with EymOS, step by step. Let’s get started.

# 👋 Hand Tracking System

We’re going to create a simple yet exciting project using EymOS. You’ll work with three services:

* Camera Service (preinstalled)
* WindowService (preinstalled)
* A custom service, HandTrackingService, which you’ll build.

### 🚀 What’s the goal?

We’ll use TensorFlow to track the position of your hand in real-time from a live camera feed, and display the results in a window using WindowService.

By the end, you’ll have a fully functional system combining computer vision and robotics—capable of real-time hand detection and visualization!

# 📂 Project Structure

Before we start coding, set up your project with this simple structure:

```text
hand_tracking/
├── services/
│   └── hand_tracking.py  # Custom HandDetectorService
├── main.py               # Main project file
└── config.json           # Configuration settings
```

### 🛠️ What each file does:

* `services/hand_tracking.py`: The custom `HandTrackingService`, where you’ll implement the hand detection logic using TensorFlow.
* `main.py`: The entry point for your project, where you’ll initialize and run the services.
* `config.json`: Configuration settings (e.g., camera parameters, detection thresholds).

Now that the structure is ready, let’s move on to writing the first lines of code!



# 🛠️ Setting up the Project

Let’s start by setting up the environment for our hand tracking project.


## 1. Create the project folder

First, create a folder where all your project files will live. You can name it hand_tracking:

```bash
mkdir hand_tracking
cd hand_tracking
```


## 2. Open the project in your IDE

You can use any IDE you’re comfortable with, but we recommend:

* [VSCode](https://code.visualstudio.com/) for its lightweight, fast setup.
* [PyCharm](https://www.jetbrains.com/pycharm/) for its advanced Python features.

Once you’ve chosen your IDE, open the `hand_tracking` folder.


## 3. Create a virtual environment

It’s a good practice to use a virtual environment to manage your dependencies. Run the following commands to create a virtual environment using `venv` and activate it:

### On Windows:
```bash
python -m venv venv
venv\Scripts\activate
```

### On Linux/MacOS:
```bash
python3 -m venv venv
source venv/bin/activate
```

> [!TIP]
> You’ll know the virtual environment is activated when you see (venv) before your command line prompt.


## 4. Install the necessary libraries

With your virtual environment active, install the two main dependencies for this project:

* **EymOS:** The middleware we’ll be using to manage services.
* **TensorFlow:** For real-time hand detection using machine learning.

Run this command to install both:

```bash
pip install eymos tensorflow
```

> [!WARNING]
> Installing TensorFlow may take some time due to its size and the necessary dependencies. Please be patient as it downloads and installs the required packages.

Now that the environment is set up, you’re ready to start coding!



# 🔧 Building the Foundation

Now that the environment is ready, we’ll start by creating the core file that will initialize and manage our services. This file will serve as the entry point for our project.


## 1. Create the Core File

In your project folder, create a file called `main.py`. Open the file and import the required dependencies adding this code:

```python
from time import sleep
from eymos import ServiceManager
from eymos.services import CameraService, WindowService
```

Next, we will create the main function where the services will be initialized, started, and stopped after a certain amount of time.

Add the following code to your main.py file:

```python
def main():
    # Initialize the service manager
    manager = ServiceManager()

    # Add the services to the manager
    camera = manager.add("camera", CameraService)
    window = manager.add("window", WindowService)

    # Start the services
    manager.start()

    # Wait 10 seconds before stopping the services
    seconds = 10
    while seconds > 0:
        log(f"Time left: {seconds}")
        sleep(1)
        seconds -= 1

    # Stop the services
    manager.stop()

if __name__ == "__main__":
    main()
```

📝 What’s happening here?

- `ServiceManager`: Manages the lifecycle of all services, including starting and stopping them.
- `CameraService`: This service handles the camera input, capturing real-time video.
- `log(<message>)`: Prints messages to the console to track the countdown.

> [!NOTE]
> If you have a camera with an LED indicator, it should turn on for the 10 seconds the service is running.

Now that we’ve set up the foundation, in the next section we’ll dive into creating our custom service.



# 🧠 Creating the Hand Tracking Service

Now, let’s create our custom service, which will eventually handle the hand tracking logic. For now, we’ll focus on setting up the structure of the service, which includes four key functions: `init()`, `destroy()`, `before()`, and `loop()`.


## 1. Create the service file

In the `services/` folder, create a new file named `hand_tracking.py`, and import the `Service` dependency from **EymOS** adding this code:

```python
from eymos import Service
```


## 2. Setting up the Class Structure

Open `hand_tracking.py` and start by defining the basic structure of the service:

```python
class HandTrackingService(Service):
    def init(self):
        """Initialize the service."""
        pass

    def destroy(self):
        """Clean up resources before stopping the service."""
        pass

    def before(self):
        """Prepare anything that needs to be initialized outside the main thread."""
        pass

    def loop(self):
        """Main loop where the hand detection logic will run."""
        pass
```

