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


### 2.1 Service initialization 

The `init()` function is one of the two mandatory functions in any service. This is where we initialize all the necessary attributes that the service will use during its lifetime. For our hand tracking service, we will prepare placeholders for the hand detection model and the camera feed.

For now, we won’t focus on TensorFlow, but we will set up the structure to initialize it later.

Add the following code to the init() function:

```python
def init(self):
    """Initialize the service."""
    # Setting up initial attributes
    self._hand_detector = None  # Placeholder for the hand detection model
    self._camera_feed = None    # Placeholder for the camera feed
    self._loop_delay = 0.2      # Control the loop speed for the service
```

This code sets up a basic structure to manage the hand detection logic and camera feed, ensuring the service is prepared to handle them once we add the TensorFlow integration.


### 2.2 Service destruction

The `destroy()` function is also mandatory and is used to clean up resources when the service is no longer needed. This ensures everything is properly shut down and no resources are left hanging.

For now, we’ll simply reset the attributes:

```python
def destroy(self):
    """Clean up resources before stopping the service."""
    self._hand_detector = None
    self._camera_feed = None
```

By doing this, we ensure that when the service is stopped, any resources (such as the hand detection model and camera feed) are cleaned up.


### 2.3 Preparing resources outside the main thread

The `before()` function is optional, but useful when you need to prepare things outside the main thread. Since initializing TensorFlow model can take time, we’ll eventually use this function to ensure it doesn’t slow down the main execution.

For now, we’ll leave it as a placeholder, do not touch it.


### 2.4 Main loop

The `loop()` function is where the core of the hand detection logic will go. This is where we’ll process the video stream and detect hand movements in real time. It runs continuously as part of a thread.

For now, we’ll leave it as a placeholder too.


### 📝 Summary:

- `init()`: Initializes the necessary attributes and prepares for TensorFlow integration.
- `destroy()`: Cleans up any resources when the service stops.
- `before()`: Prepares the hand detection model (in the future, TensorFlow) outside the main thread.
- `loop()`: The core execution loop, where the hand detection logic will run continuously.


