# Daily Training Diary – Applied AI

**Training period:** 22 June 2026 – 24 July 2026 (Monday to Friday; Saturdays and Sundays off)
**Domain:** Applied Artificial Intelligence
**Project:** MedGuard Sentinel – Continuous Biometric Security System for Medical Workstations
**Trainee:** [Your Name] | **Organisation:** [Company Name]

| Phase | Weeks | Focus |
|---|---|---|
| Learning | Week 1 – Week 2 | Core AI topics (ML, Neural Networks, CNN, Computer Vision, NLP, LLMs, RAG) |
| Project | Week 3 – Week 5 | Design, development and testing of MedGuard Sentinel |

---

## Week 1 – AI Foundations

### Day 1 – Mon, 22 Jun 2026: Orientation and Introduction to AI
- Attended the orientation session and was introduced to the trainers, the training schedule and the evaluation process.
- Learned the difference between Artificial Intelligence, Machine Learning and Deep Learning.
- Discussed real-world AI applications in healthcare, finance, security and automation.
- Set up the development environment: Python, VS Code and Git.

### Day 2 – Tue, 23 Jun 2026: Python for AI
- Revised core Python: lists, dictionaries, functions, classes and file handling.
- Practised NumPy arrays and vectorised operations used in AI workloads.
- Used Pandas to load, clean and analyse a sample dataset.
- Created basic charts (line, bar, histogram) with Matplotlib.

### Day 3 – Wed, 24 Jun 2026: Machine Learning Fundamentals
- Learned supervised and unsupervised learning with examples of each.
- Understood train/test split, overfitting and underfitting.
- Studied evaluation metrics: accuracy, precision, recall and F1-score.
- Built a simple classification model with scikit-learn.

### Day 4 – Thu, 25 Jun 2026: Neural Networks
- Learned how a perceptron and multi-layer neural networks work.
- Studied activation functions (sigmoid, ReLU, softmax) and loss functions.
- Understood gradient descent and backpropagation.
- Trained a small neural network on handwritten digit images.

### Day 5 – Fri, 26 Jun 2026: Convolutional Neural Networks (CNN)
- Learned why CNNs are suited to image data.
- Studied convolution, filters, feature maps, pooling and fully connected layers.
- Explored well-known architectures such as LeNet, VGG and ResNet at a conceptual level.
- Built and trained a basic CNN for image classification.

## Week 2 – Applied AI Topics

### Day 6 – Mon, 29 Jun 2026: Transfer Learning and OpenCV
- Learned transfer learning and how pre-trained CNNs save training time and data.
- Introduction to OpenCV: reading images, colour spaces and grey-scale conversion.
- Practised resizing, blurring and edge detection.
- Accessed the webcam with OpenCV and displayed a live video feed.

### Day 7 – Tue, 30 Jun 2026: Face Detection and Recognition
- Studied the Viola–Jones method and Haar cascade classifiers for face detection.
- Learned Local Binary Patterns (LBP) and the LBPH face recogniser.
- Built a small demo that detects faces in a live webcam feed.
- Compared classical face recognition with deep-learning approaches.

### Day 8 – Wed, 01 Jul 2026: NLP, Transformers and LLMs
- Learned NLP basics: tokenisation, embeddings and text classification.
- Understood the transformer architecture and the attention mechanism.
- Explored how Large Language Models (LLMs) are trained and used.
- Practised prompt engineering techniques for better LLM responses.

### Day 9 – Thu, 02 Jul 2026: Retrieval-Augmented Generation (RAG)
- Learned why LLMs need external knowledge and how RAG solves this.
- Studied text embeddings, vector databases and similarity search.
- Understood the RAG pipeline: document loading, chunking, retrieval and generation.
- Built a simple question-answering demo over a set of documents.

### Day 10 – Fri, 03 Jul 2026: AI Ethics and Project Selection
- Discussed AI ethics, bias, privacy and responsible use of AI.
- Studied data security and privacy needs in healthcare systems.
- Brainstormed project ideas with the mentor.
- Finalised the project topic: MedGuard Sentinel, a continuous biometric security system for medical workstations.

## Week 3 – Project Start: Analysis, Design and Setup

### Day 11 – Mon, 06 Jul 2026: Problem Study and Requirement Analysis
- Studied the problem of unattended, logged-in computers in hospitals.
- Analysed the limitations of one-time login and inactivity timeouts.
- Listed functional and non-functional requirements of the system.
- Carried out the technical, economic and operational feasibility study.

### Day 12 – Tue, 07 Jul 2026: System Design
- Designed the layered system architecture (UI, logic and data layers).
- Prepared Data Flow Diagrams (Level 0 and Level 1) and UML diagrams.
- Designed the database with `users` and `sessions` tables and an ER diagram.
- Defined the security rules: absence lock, intruder lock and ghost-input lock.

### Day 13 – Wed, 08 Jul 2026: Project Setup and Database Layer
- Created the project folder structure and the `requirements.txt` file.
- Wrote the configuration module with all paths and security thresholds.
- Implemented the SQLite database manager with thread-safe access.
- Tested inserting, fetching and deleting user records.

### Day 14 – Thu, 09 Jul 2026: Password Security and Hardware Binding
- Implemented secure password hashing with salted PBKDF2-HMAC-SHA256.
- Added constant-time password verification to resist timing attacks.
- Implemented MAC address based workstation binding for each account.
- Tested login checks with correct, wrong and legacy passwords.

### Day 15 – Fri, 10 Jul 2026: User Interface – Login and Registration
- Built the main application window using Tkinter.
- Designed the login screen with Employee ID and password fields.
- Designed the user registration (enrolment) form.
- Added input validation and clear error messages.

## Week 4 – Core Development

### Day 16 – Mon, 13 Jul 2026: Biometric Enrolment
- Implemented webcam capture of 50 frames with a live preview during enrolment.
- Added a camera warm-up period for correct exposure.
- Detected and cropped the largest face in each frame and saved the samples.
- Handled errors such as no camera, no face detected and duplicate Employee ID.

### Day 17 – Tue, 14 Jul 2026: Training the Face Recogniser
- Trained the LBPH face recogniser on the saved face samples.
- Implemented incremental model updates so new users are added without retraining old ones.
- Saved and loaded the trained model (`trainer.yml`).
- Tested recognition accuracy and chose a suitable confidence threshold.

### Day 18 – Wed, 15 Jul 2026: Login Flow and Dashboard
- Connected the login screen with password and hardware verification.
- Started an audited session in the database after successful login.
- Built the monitoring dashboard with a live camera feed and status line.
- Made GUI updates thread-safe so the interface stays responsive.

### Day 19 – Thu, 16 Jul 2026: Sentinel Monitoring Thread
- Created the background Sentinel thread for continuous face recognition.
- Added keyboard and mouse activity tracking with pynput.
- Implemented the absence rule: warning after 5 s and auto-lock after 10 s.
- Tested the monitoring loop for stability and CPU usage.

### Day 20 – Fri, 17 Jul 2026: Lockdown Screen and Two-Factor Unlock
- Built the full-screen, always-on-top lockdown overlay.
- Blocked closing of the lock screen with Alt+F4.
- Implemented two-factor unlock: correct password plus live face match within 2 seconds.
- Tested lock and unlock in different scenarios.

## Week 5 – Advanced Features, Testing and Documentation

### Day 21 – Mon, 20 Jul 2026: Advanced Security Features
- Implemented ghost-input detection (keyboard/mouse used while no face is present).
- Added the unknown-person lock after 20 consecutive unrecognised frames.
- Added the shoulder-surfing alert when extra faces appear behind the user.
- Tested each rule separately.

### Day 22 – Tue, 21 Jul 2026: Evidence Capture and Session Logging
- Saved a timestamped photograph on every lock event as evidence.
- Saved an audit photograph at the time of enrolment.
- Recorded session end time and number of security events at logout.
- Ensured the session is saved even when the window is closed.

### Day 23 – Wed, 22 Jul 2026: Testing and Bug Fixing
- Prepared a test plan with 26 test cases covering all modules.
- Performed unit, integration and system testing.
- Fixed bugs found during testing.
- Recorded the results of each test case.

### Day 24 – Thu, 23 Jul 2026: Hardening and Utilities
- Added error handling for camera, file and database operations.
- Added an automatic dependency check and installation at start-up.
- Created a factory reset utility to clear all data safely.
- Cleaned up the code and added comments as per PEP 8.

### Day 25 – Fri, 24 Jul 2026: Final Demo and Documentation
- Gave the final project demonstration to the mentor.
- Prepared the project documentation and training report.
- Prepared the project presentation.
- Received feedback and completed the training.

---

**Total working days:** 25
