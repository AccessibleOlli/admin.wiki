# User Journeys
https://ibm.box.com/s/z9vuzzabiuc9rfg3ccx6nibsybj38a9q

## Personalized experiences

**Brent experience flow:**
https://docs.google.com/document/d/13SabeY1dz5RbOy6cw6f3wUpeie6t2hYEgQDRyeugyeI/edit

**Alex experience flow:**
https://realtimeboard.com/app/board/o9J_k0qGe2M=/

## Murals

[Mural Map](https://ibm.ent.box.com/folder/36942862524)
 
[Perry's Software Design Mural](https://app.mural.ly/t/esdoamin2505/m/esdoamin2505/1507173528076/c4b1f5355d81b24d5703e70313e8a42aa7c9754f) 
- [User Scenario/CES Story Mural](https://app.mural.ly/t/esdoamin2505/m/esdoamin2505/1505356816304/69989c167e29b3e6e9980cc0c5c50aa390481feb)
- [Rochester Routes Mural](https://app.mural.ly/t/esdoamin2505/m/esdoamin2505/1507325548932/743e3fc31d6bd06f0eeb8f2fb2805ed1cc6d13df) (We are doing Red Route, first one) 
- [Accessible Olli CES IOT Design Mural](https://app.mural.ly/t/esdoamin2505/m/esdoamin2505/1504785349254/c17afaab18e583ac7ce2a3f8799a2721ccda6db4)
- [Movement/Orchestration Mural](https://app.mural.ly/t/esdoamin2505/m/esdoamin2505/1507841501631/3749dfc790807399dc19894420a436f9643b2cc5)


## Booth Layout

There will literally be 7 projectors in the roof of the Olli bus.   Each thing called a monitor, below, is actually a projected image.  Each is from a separate HDMI feed to an individual projector.   Monitors 4, 5a, 5b, 5c, 6 will all be showing parts of the video.  The "trick" will be to coordinate them so it looks to the person inside the bus, like it is moving down the street.  

[[https://github.com/AccessibleOlli/admin/blob/master/graphics/roller.gif]]

Because we won't be able to install anything on the real projectors on the real bus until the final stages of build, we need to have the ability to fine tune the actual view in a given projection... to make sure they all line up.    We need to be able to take a subset of the 360 view, and map it to an individual projection, which would be a corresponding part of the real life view.  This will all have to align to the sides of the window and such, and so you could imagine, will take a lot of fine tuning. 

[[https://github.com/AccessibleOlli/admin/blob/master/graphics/projectors.gif]]

_(Note, these "Projections" will get english names to be clearer in the JSON)_

So ultimately, we need 5 separate Mp4 videos that represent the Views on the left, and projectible into the 5 windows on the right.  Realistically, we will not have the precise dimensions and angles in the digagram on the right, until it is done being built, very near the end... so we need to plan on being about to adust the views as necessary untill we get them all lined up.   We will programatically slow/ start/ stop the video to simulate when the bus is coming to a bus stop.   

In the displays, we'll add informational pop-ups (factoids) that will be separate react components that appear to float along with the things that are being described.  These are separate from the videos, but will have to track along with them.