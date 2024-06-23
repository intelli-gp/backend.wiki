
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

1. User Registration:

New users can create an account by providing essential information such as name, email address, and password.
An email verification step is included to confirm the user's identity and prevent unauthorized access.
2. Secure Login:

Existing users can log in using their registered email and password.
The system employs industry-standard encryption protocols to protect login credentials and personal information.

3. Recovering password

The password reset functionality begins by verifying the user's existence using Prisma ORM, which facilitates seamless database interactions. Upon confirmation, a unique UUID token is generated using the uuid package, serving as a secure, time-sensitive token for the reset process. This token is then stored in a cache, powered by Redis, using a custom cacheService that manages temporary storage and expiration, ensuring the token's validity for 15 minutes. An email, containing the reset instructions and the token, is dispatched to the user via a mailService, which utilizes email templates to streamline communication.
 For the final step, when the user submits the new password along with the token, the system retrieves and validates the token from the cache. Upon successful validation, the password is hashed using a secure hashing function, potentially leveraging bcrypt, before updating it in the database. This comprehensive approach ensures that password reset requests are handled securely and efficiently, utilizing a combination of Prisma ORM, UUID generation, caching mechanisms, and email services.

4. Two-Factor Authentication (2FA):

To enhance security, users can enable two-factor authentication.
We use otplib for generating QR codes that create OTPs (One-Time Passwords) with the same secret code stored on our server.
This second layer of security requires users to enter an OTP generated by an authenticator app on their mobile device, in addition to their password.

5.Google Integration:

Users have the option to sign up or log in using their Google email. This integration simplifies the authentication process while maintaining security.

# Study Planner Feature 

The Study Planner feature of the Mujedd website is designed to help students organize and manage their study schedules efficiently. By providing a comprehensive planning tool, Mujedd enables students to optimize their time, set clear goals, and track their progress, ultimately enhancing their academic performance.