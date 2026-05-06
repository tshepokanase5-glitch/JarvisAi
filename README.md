# JarvisAi
Personal AI assistant inspired by JARVIS from Iron Man.
Camera
   ↓
OpenCV
   ↓
AI Detection Model
   ↓
Jarvis Brain
   ↓
Voice Responseimport cv2

camera = cv2.VideoCapture(0)

while True:
    success, frame = camera.read()

    cv2.imshow("Jarvis Vision", frame)

    if cv2.waitKey(1) == 27:
        break

camera.release()
cv2.destroyAllWindows()
