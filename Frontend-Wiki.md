##  Welcome to the IU2016_FrontEnd wiki!

To make life easier, no PHP for font developer.

HTML5/CSS3/Jquery + REST API = All

More reading: http://www.slideshare.net/TelerikAcademy/11-external-data-access-with-jquery-and-ajax

## What kind of data we get from REST API?

example: http://52.23.91.16/cake/Stars.json

data = {
    "stars": [
        {
            "Star": {
                "id": "1",
                "name": "admin",
                "description": "admin star",
                "galaxy_id": "1"
            },
            "Galaxy": {
                "id": "1",
                "name": "Milky Way",
                "description": "where earth in",
                "quadrant_id": "1"
            },
            "GalaxyStarEdge": {
                "star_id": "3",
                "galaxy_id": "1"
            }
        },
        {
            "Star": {
                "id": "2",
                "name": "Jupiter",
                "description": "test",
                "galaxy_id": "1"
            },
            "Galaxy": {
                "id": "1",
                "name": "Milky Way",
                "description": "where earth in",
                "quadrant_id": "1"
            },
            "GalaxyStarEdge": {
                "star_id": "3",
                "galaxy_id": "1"
            }
        },
        {
            "Star": {
                "id": "3",
                "name": "Mars",
                "description": "Bring 'the Martian' home",
                "galaxy_id": "1"
            },
            "Galaxy": {
                "id": "1",
                "name": "Milky Way",
                "description": "where earth in",
                "quadrant_id": "1"
            },
            "GalaxyStarEdge": {
                "star_id": "3",
                "galaxy_id": "1"
            }
        },
        {
            "Star": {
                "id": "4",
                "name": "Moon",
                "description": "test",
                "galaxy_id": "1"
            },
            "Galaxy": {
                "id": "1",
                "name": "Milky Way",
                "description": "where earth in",
                "quadrant_id": "1"
            },
            "GalaxyStarEdge": {
                "star_id": "3",
                "galaxy_id": "1"
            }
        }
    ]
}


More about JSON: http://www.w3schools.com/json/

## APP js library: IU.JS

###Usage 

1. Create new instance of App Class:   var app = new IU.App();

###Reference

Constructor

App()

##Properties
.user

.header

.galaxies

.systems

.planets

.message


##Methods
.init(dom1,dom2,dom3,dom4)

.login()

.signup()

.logout()

.getGalaxies(callback)

.drawGalaxies()

.getSystems(id)

.drawSystems()

.drawUniverseBackground(domClass)

.addPlanet()

.eidtPlanet()

.leaveSystem()
