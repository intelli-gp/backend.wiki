
In today's fast-paced educational environment, students often find themselves overwhelmed by the need to navigate multiple platforms to create an effective study environment. This fragmentation can lead to inefficiencies and distractions, hindering academic performance. The need to use various tools such as Notion for study planning, Medium for in-depth articles, online groups for peer support, and specific educators for effective teaching methods can be daunting and time-consuming.

Mujedd was created to address these challenges by providing a comprehensive solution that consolidates all essential study tools into a single platform. Our goal is to enhance the productivity and efficiency of students by offering a seamless, integrated study experience. By eliminating the need to switch between different platforms, Mujedd helps students focus more on their studies and less on managing multiple resources.

## Objectives of Mujedd

* Centralized Study Management: Mujedd aims to centralize all study-related activities, reducing the cognitive load and time spent on managing different tools and platforms.
* Enhanced Learning Resources: By providing a curated collection of articles, Mujedd ensures that students have access to high-quality learning materials tailored to their needs.
* Productivity Tools: Incorporating tools like the Pomodoro timer and a study planner, Mujedd helps students manage their time effectively and maintain a balanced study routine.
* Collaborative Learning: With chat groups and community features, Mujedd fosters a collaborative learning environment where students can support each other, share knowledge, and stay motivated.
* Personalized Recommendations: The platform offers course recommendations based on individual learning preferences and requirements, helping students find the most relevant and beneficial educational content.

## Features of Mujedd

* Video Generation AI: Enables students to create engaging and personalized educational videos to enhance their learning experience.
* AI Helper: Provides instant assistance and answers to a wide range of academic questions, making study sessions more efficient.
* Study Planner: Helps students organize and track their study schedules, ensuring that they stay on top of their academic responsibilities.
* Pomodoro Timer: Aids in time management by implementing the Pomodoro technique, which improves focus and productivity.
* Chat Groups: Facilitates peer-to-peer communication and collaboration, fostering a supportive study community.
* Articles: Allow the users to add and check the atricles of the other users.
* Course Recommendations: Suggests relevant courses based on the student’s learning needs and preferences, ensuring they receive the best educational resources.
Mujedd is dedicated to making the study experience more productive and efficient by integrating all necessary tools into one cohesive platform. By leveraging advanced technologies and fostering a collaborative learning environment, Mujedd empowers students to achieve their academic goals with greater ease and efficiency.
***
# Authentication Feature 

The Authentication feature of the Mujedd website is designed to provide a secure, seamless, and user-friendly access experience for all users. It ensures that only authorized individuals can access the platform's tools and resources, maintaining the integrity and security of the learning environment.

## Key Components of the Authentication Feature:

*  User Registration:

New users can create an account by providing essential information such as name, email address, and password.
An email verification step is included to confirm the user's identity and prevent unauthorized access.

* Secure Login:

Existing users can log in using their registered email and password.
The system employs industry-standard encryption protocols to protect login credentials and personal information.

*  Recovering password

The password reset functionality begins by verifying the user's existence using Prisma ORM, which facilitates seamless database interactions. Upon confirmation, a unique UUID token is generated using the uuid package, serving as a secure, time-sensitive token for the reset process. This token is then stored in a cache, powered by Redis, using a custom cacheService that manages temporary storage and expiration, ensuring the token's validity for 15 minutes. An email, containing the reset instructions and the token, is dispatched to the user via a mailService, which utilizes email templates to streamline communication.
 For the final step, when the user submits the new password along with the token, the system retrieves and validates the token from the cache. Upon successful validation, the password is hashed using a secure hashing function, potentially leveraging bcrypt, before updating it in the database. This comprehensive approach ensures that password reset requests are handled securely and efficiently, utilizing a combination of Prisma ORM, UUID generation, caching mechanisms, and email services.

*  Two-Factor Authentication (2FA):

To enhance security, users can enable two-factor authentication.
We use otplib for generating QR codes that create OTPs (One-Time Passwords) with the same secret code stored on our server.
This second layer of security requires users to enter an OTP generated by an authenticator app on their mobile device, in addition to their password.

*  Google Integration:

Users have the option to sign up or log in using their Google email. This integration simplifies the authentication process while maintaining security.

# Study Planner Feature 

The Study Planner feature of the Mujedd website is designed to help students organize and manage their study schedules efficiently. By providing a comprehensive planning tool, Mujedd enables students to optimize their time, set clear goals, and track their progress, ultimately enhancing their academic performance.

## Key Components of the Study Planner Feature:

* Customizable Study Schedules:

Students can create personalized study schedules tailored to their specific needs and academic requirements. The planner allows users to view their schedules by day, week, or month, offering flexibility in planning and visualization.

* Task Management:

Students have the option to add, edit, or delete tasks as needed, keeping their study plans up to date and relevant. This flexibility ensures that their schedules remain accurate and reflective of their current workload and priorities.


# Pomodoro Timer Feature 

Our website features a Pomodoro timer designed to help you manage your study sessions effectively. The timer follows a structured cycle of 25-minute work sessions followed by 5-minute breaks. After three consecutive work sessions, you are given a longer 15-minute break. This systematic approach helps maintain focus and productivity while ensuring adequate rest periods.

## Key Components of the Pomodoro Timer Feature:

* Structured Study Sessions: The 25-minute work sessions are designed to maximize concentration and minimize distractions, promoting efficient use of study time.
* Regular Breaks: Short 5-minute breaks between sessions help prevent burnout and maintain mental sharpness.
* Long Breaks: A 15-minute break after three work sessions provides ample time to recharge, further enhancing productivity.
## Technical Implementation:

* The timer continues to count down even if you navigate to other features on the website, ensuring uninterrupted time management.
* It remains visible in the browser tab, allowing you to monitor your study session at a glance.
* This functionality is powered by the Web Worker package, which creates a separate thread running in the background, ensuring the main thread remains unaffected and the timer remains accurate.
By integrating the Pomodoro timer, our website helps you maintain a balanced and productive study routine, ensuring you get the most out of your study sessions.

# Subscription Feature 

The Subscription feature of the Mujedd website provides users with access to premium tools and resources that enhance their study experience. This feature is designed to offer additional benefits and advanced functionalities to users who choose to subscribe, ensuring they have all the necessary tools to optimize their learning process.

## Benefits of the Subscription Feature:

* Access to Premium Content: Subscribers gain access to exclusive articles, advanced study materials, and specialized courses.
* Enhanced Tools: Premium features such as extended Pomodoro timers, personalized AI assistance, and advanced analytics are available to subscribers.
* Priority Support: Subscribers receive priority customer support to resolve any issues quickly and efficiently.

## Technical Details:

The subscription functionality in our application utilizes Stripe for secure payment processing. Here's how it works:

### Frontend Implementation:

* The @stripe/react-stripe-js library is used to handle payment methods, allowing users to securely enter their card details.
* The user interface is designed to provide a seamless and user-friendly payment experience.

### Backend Implementation:

A dedicated StripeService interacts with Stripe's API to manage the entire subscription process.

This service handles the following tasks: 
* Attaching payment methods to user profiles.
* Creating and managing subscriptions based on the selected plan.
* Setting and updating default payment methods.
* When a user subscribes, the service either updates existing subscriptions or creates new ones, ensuring that the user's selected plan is correctly applied.

### Security and Compliance:

* Secure Payment Processing: Integration with Stripe ensures that all payment information is processed securely, maintaining PCI DSS (Payment Card Industry Data Security Standard) compliance.
* Reliable Management: The subscription management system is robust and reliable, providing users with a seamless experience when upgrading or managing their subscriptions.