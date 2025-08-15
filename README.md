# Mini Minecraft Clone

This project is a 3D procedural world generation game inspired by Minecraft, built from the ground up in C++. It features an infinitely generating world composed of block-based terrain, multiple biomes, and a player with physics-based movement and interaction capabilities.

[![Mini-Minecraft Demo](images/thumbnail.jpg)](https://vimeo.com/1083044056)

**[Watch the Full Demo on Vimeo](https://vimeo.com/1083044056)**

## Key Features

*   **Procedural & Infinite World:** The world is generated procedurally using Perlin noise, creating natural-looking landscapes. To create the illusion of an infinite world while maintaining performance, the world is divided into "chunks" that are dynamically loaded/unloaded on separate threads as the player explores.

    ![Procedural terrain generation showcasing various biomes and landscapes.](images/terrain_generation.gif)

*   **Diverse Biomes:** The world is composed of several distinct biomes, including grasslands, mountains, deserts, and tundras. Biome placement is determined by procedurally generated temperature and moisture maps.

    ![A showcase of the different biomes in the game.](images/biomes.gif)

*   **Player Physics and Interaction:** The player can move through the world with physics-based acceleration and gravity. Collision detection is implemented using ray-marching, and the player can add and remove blocks from the world.

    ![A demonstration of the player's physics-based movement and interaction with the world.](images/player_physics.gif)

*   **3D Graphics and Texturing:** The world is rendered in 3D using OpenGL. Blocks are textured using a sprite sheet, and Lambertian shading is applied for realistic lighting.

    ![A showcase of the different block types available in the game.](images/blocks.gif)

## Technologies

*   **C++:** The core language for the entire project.
*   **OpenGL:** Used for all 2D and 3D rendering.
*   **GLSL (OpenGL Shading Language):** For writing the vertex and fragment shaders.
*   **Qt Framework:** Used for creating the application window, handling user input (keyboard and mouse), and managing the OpenGL context.
*   **Standard C++ Libraries (`<thread>`, `<mutex>`):** For multi-threaded terrain generation.
