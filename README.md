
# Raspberry Pi Camera Capture and Email Notification

**Embedded Systems Course Project · Control and Automation Engineering**

A lightweight Python application running on Raspberry Pi 5 that captures an image from a camera, saves it locally, and sends it as an email attachment through Gmail SMTP.

## Features

- Camera capture using OpenCV and V4L2.
- Automatic creation of the image storage directory.
- Local JPEG image storage.
- Email delivery with an image attachment.
- SMTP communication secured with STARTTLS.
- Basic camera and email error handling.

## Hardware and Software

| Component | Specification |
| --- | --- |
| Board | Raspberry Pi 5 |
| Operating system | Raspberry Pi OS |
| Camera | V4L2-compatible camera |
| Programming language | Python 3 |
| Image capture | OpenCV |
| Email communication | Gmail SMTP |

## Installation

Install OpenCV on Raspberry Pi OS:

```bash
sudo apt update
sudo apt install python3-opencv
```

Clone the repository:

```bash
git clone https://github.com/buibob120404/DoAn_Nhung.git
cd DoAn_Nhung
```

## Configuration

Edit the following variables in `send_photo_mail.py`:

```python
EMAIL_SENDER = "sender@gmail.com"
EMAIL_PASSWORD = "your_16_char_app_password"
EMAIL_RECEIVER = "receiver@gmail.com"
CAMERA_ID = 0
```

Use a valid Gmail App Password rather than your regular account password. App Passwords require two-step verification and account eligibility.

Do not commit real credentials to GitHub.

## Usage

Connect the camera, ensure internet access, and run:

```bash
python3 send_photo_mail.py
```

The application initializes the camera, waits two seconds for stabilization, captures one image, saves it to `Do_An/anh_chup_tu_pi.jpg`, and sends it to the configured email recipient.

If the camera cannot be opened, try changing `CAMERA_ID` from `0` to `1`.

## Scope and Limitations

The application captures and sends one image per execution. Continuous monitoring, scheduled capture, GPIO triggering, and automatic retry mechanisms are outside the scope of this implementation.

## Learning Outcomes

- Python application development on Embedded Linux.
- Camera interfacing and image acquisition.
- Local file management.
- Network communication using SMTP.
- Basic peripheral and communication error handling.
