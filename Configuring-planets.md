# Configuring planets

Configuring planets means manipulating with planets. PlanetMOV allows you create planets, set planet's values, specify their shaders and scripts. Any manipulating happens over "assets/planet-mov.json" file. It contains planets and environment information.

The configuration file assumes that this is a json, so you should write it with json structure rules. 

## Labels set

Possible keywords:
### Settings:
   - **version**
     - Sets config version. Using it you can set config structure standard

   - **planets**
     - Set global array of planets. This value expects object containing planets

### In planet use
   - **radius | size**
     - Sets planet's size. This value expects a number(float or integer)

   - **position | pos**
     - Sets planet's position. This values expects an array of two numbers(float or integer)

   - **fragmentShader | fShader**
     - Sets planet's shader. This value expects a string

   - **luaScript | script**
     - Sets planet's behavior script. This value expects a string

## Example

Config structure:
```
{
   "version": "...",
   "planets": {
      ...
   }
}
```

To create planet you can add planet with specified name to planets list:
```
"Sun": {
    ...
}
```

Fully defined config file:
```
{
    "version": "1.0.0",
    "planets": {
        "Sun" : {
            "radius": 7.0,
            "position" : [ 0, 0 ],

            "fShader" : "samples/shaders/sunShader.fs.glsl"
        }
    }

}

```