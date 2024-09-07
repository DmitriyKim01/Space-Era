# Space Era

## Overview

**Space Era** is an front-end concept website that simulates the experience of booking intergalactic trips. 

![App Screenshot](./screenshots/home_view.png)

## Demo

[Go to Web Demo](https://space-era.dmitriykim.ca)

[Go to Screenshots](#screenshots)

## Personal Note

This project holds a special place in my heart because it marks my first front-end website after four months of practice in college. Throughout its development, I applied all the knowledge and skills I’ve gained, not just as a web developer but also as a 3D enthusiast  by modeling four different planets in [blender](https://www.blender.org/). Additionally, this project serves as the final assignment for my Web Development 1 course. While we were given creative freedom in art and design choices, there were still many technical limitations to consider. 

For a detailed list of project requirements, please refer to the `requirements.pdf` file in the root directory."

## Features 

### Implemented

- [x] Fancy animations
- [x] Spinning 3d models of the planets  
- [x] Light/Dark mode
- [x] Login Page
- [x] Tickets price calculator
- [x] Acceccible UI by using contrasting colors
- [x] Design proposal
- [x] Well-structured website template HTML & CSS
- [x] Consistent design across pages 

## Deployment (Docker)

The network infrastructure of my demo:

![App Screenshot](./screenshots/network.png)

### Basic Instructions for Local Deployment

1. **Clone the project**

    ```bash
    git clone https://gitlab.com/DmitriyKim01/space-era.git
    ```

2. **Change to the project directory**

    ```bash
    cd space-era
    ```

5. **Create  docker compose file**

    ```bash
    nano docker-compose.yaml
    ```

    ```bash
    version: '3'
    services:
    website:
        image: nginx:latest
        container_name: space_era
        volumes:
        - os/path/to/html/folder/:/usr/share/nginx/html
        ports:
        - <port_specified>:80
        restart: always
    ```

6. **Build and run the docker container**

    ```bash
    docker compose up -d
    ```

7. **Check if docker container is running**

 
    ```bash
    docker ps
    ```

8. **Check in the browser if the website is working**

    ```http
    http://localhost:<port_specified>
    ```
## Screenshots

### Earth 

![App Screenshot](./screenshots/home_view.png)

### Info Page

![App Screenshot](./screenshots/info.png)

### Light Mode
![App Screenshot](./screenshots/light_mode.png)

### Moon

![App Screenshot](./screenshots/moon.png)

### Mars

![App Screenshot](./screenshots/mars.png)

### Jupiter

![App Screenshot](./screenshots/jupiter.png)


### Project requirements

![App Screenshot](./screenshots/requirement.png)
![App Screenshot](./screenshots/requirement1.png)
![App Screenshot](./screenshots/requirement2.png)


# Authors 
- [@DmitriyKim01](https://gitlab.com/DmitriyKim01)
