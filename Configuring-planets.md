# Configuring planets

Configuring planets means manipulating with planets. PlanetMOV allows you create planets, set planet's values, specify their shaders and scripts. Any manipulating happens over "assets/planet-mov.json" file. It contains planets and environment information.

## Labels set

Possible structures:
   - **radius | size**
     - Set planet's size. This value expects a number(float or integer)
   - **position | pos**
     - Set planet's position. This values expects an array of two numbers(float or integer)
   - **fragmentShader | fShader**
     - Set planet's shader. This value expects astring