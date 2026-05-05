
# Authentication System

A secure authentication engine implementing stateless JWT sessions, refresh token families, and global logout capabilities to mitigate common web vulnerabilities.

## Features

- JWT Authentication: Implemented secure, stateless user sessions using Access and Refresh tokens.

- Token Rotation: Developed a refresh token rotation strategy to prevent session hijacking and replay attacks.

- Blacklisting: Integrated a server-side token blacklisting system to facilitate immediate session invalidation upon logout.

- Multi-Device Logout: Engineered a "Logout from all devices" feature by invalidating entire refresh token families.

- Multi-Device Logout: Engineered a "Logout from all devices" feature by invalidating entire refresh token families.

- OTP Verification: Built a secure account verification flow using One-Time Passwords (OTP) for enhanced identity assurance.

- Session Management: Managed lifecycle states for user sessions to ensure a seamless and secure logout system.