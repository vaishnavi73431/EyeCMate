# EyeCMate
An intelligent web application designed to combat digital eye strain using real-time webcam analysis.
In today's digital age, many of us spend countless hours in front of screens, leading to a prevalent issue known as Digital Eye Strain or Computer Vision Syndrome. This condition is caused by several unhealthy habits, including:

Reduced Blink Rate: Staring at screens causes us to blink less frequently, leading to dry, irritated, and tired eyes.

Continuous Eye Focus: Focusing on a fixed, close-up screen for extended periods fatigues the eye muscles.

Forgetting Breaks: We often get absorbed in our work and forget to take necessary breaks, causing strain to accumulate over time.

✨ Solution
EyeCMate is a proactive, browser-based solution that acts as your personal AI companion to foster healthier screen habits. It uses your webcam and the power of Google's MediaPipe Face Mesh model to monitor your eye health in real-time and provide actionable alerts, preventing eye strain before it becomes a problem.

🚀 Key Features
Real-time Blink Detection: The application calculates your Blinks Per Minute (BPM) and provides feedback to encourage more frequent blinking.

AI-Powered Eye Strain Detection: By analyzing your Eye Aspect Ratio (EAR) over time, the app can detect signs of fatigue and alert you to take a rest.

Automated 20-20-20 Rule Timer: A visual countdown timer and OS-level notifications remind you every 20 minutes to look 20 feet away for 20 seconds.

Interactive UI: Features a stunning, interactive 3D background powered by Spline and a clean, modern dashboard that animates into view.

User Registration Flow: Includes a functional multi-step modal for user registration (Email and OTP steps).

No Installation Needed: Runs entirely in the browser with no required installations or backend dependencies.

🛠️ Tech Stack
Frontend: HTML5, CSS3, JavaScript (ES6 Modules)

Styling: Tailwind CSS

AI & Machine Learning: MediaPipe Face Mesh for real-time facial landmark detection.

3D Graphics: Spline Viewer for the interactive hero background.
Botpress WebChat for your floating AI chatbot support

⚙️ How to Run Locally
Because this application uses advanced browser features like webcam access and loads external AI models, you cannot run it by simply double-clicking the index.html file due to browser security policies (CORS).

You must serve the file from a local server. The easiest way to do this is with the Live Server extension in Visual Studio Code.

Clone or Download the Repository:
Get the project files onto your local machine.

Install VS Code & Live Server:
If you don't have it, install Visual Studio Code. Then, open VS Code, go to the Extensions view, and install the "Live Server" extension by Ritwick Dey.

Open the Project Folder:
In VS Code, open the folder containing the index.html file.

Go Live!
Right-click anywhere inside the index.html file and select "Open with Live Server". Alternatively, you can click the "Go Live" button in the bottom-right corner of the VS Code status bar.

Your browser will automatically open with the application running correctly.

🏛️ Architecture
The application operates on a simple, single-page architecture. For a detailed breakdown of the user flow, data processing, and system logic, please see the architecture.md file.

🙏 Credits
3D Scene: The interactive hero background is from Spline.
