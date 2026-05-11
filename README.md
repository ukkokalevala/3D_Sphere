Concept Overview
The sketch draws a 3D wireframe globe on your OLED screen. It uses trigonometric math to project 3D latitude and longitude lines onto the 2D screen. The result looks like a spinning Earth grid.
________________________________________
 Core Logic Breakdown
1. Sphere Mathematics
• The “Earth” is represented as a sphere with radius r.
• Points on the sphere are calculated using spherical coordinates:
• x = r * cos(lat) * cos(lon)
• y = r * sin(lat)
• z = r * cos(lat) * sin(lon)
• lat (latitude) and lon (longitude) angles sweep across the sphere to generate grid lines.
________________________________________
2. Rotation
• To make the sphere appear to spin, every frame updates an angle of rotation.
• The 3D coordinates (x, y, z) are rotated around the Y-axis using:
• x' = x * cos(angle) - z * sin(angle)
• z' = x * sin(angle) + z * cos(angle)
• This continuously changes which side of the globe you’re looking at.
________________________________________
3. 3D → 2D Projection
• The rotated 3D points are “projected” onto the flat OLED screen using perspective math:
• scale = radius / (radius + z')
• screenX = centerX + x' * scale
• screenY = centerY + y' * scale
• This gives a sense of depth, so points farther away look smaller — just like a real globe.
________________________________________
4. Drawing the Grid
• Longitude lines are drawn by keeping longitude fixed and sweeping latitude.
• Latitude lines are drawn by keeping latitude fixed and sweeping longitude.
• Each pair of projected points is connected with small lines to make smooth grid curves.
________________________________________
5. Display Refresh
• Each frame clears the screen, updates the rotation angle, and redraws all grid lines.
• This constant redrawing creates the illusion of smooth motion.
________________________________________
 Hardware Interaction
• OLED Display (SSD1306) → shows the graphics (I2C).
• ESP32-C3 → performs all the trigonometric math and drawing operations.
• No extra sensors are needed — everything is computed in real time.
________________________________________
 Result
You get a lightweight 3D globe wireframe animation, complete with latitude and longitude grid lines, rotating smoothly like a miniature digital Earth.
