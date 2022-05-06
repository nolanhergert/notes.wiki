# Key Concepts
Presentation to high school robotics kids. Should be interactive.

https://docs.google.com/presentation/d/1frQkKaFT0bOdcqllrshNjaj2jLVIr6HJYRQ0E_OdkTM/edit
  * But lots to throw away and start from scratch on.


## Version Control
Most programmers in h.s. know this already. Really easy to detect differences in files.

## Infrastructure as Code
Container spec files allow you to easily version control your scriptable instructions for creating your containers. Easily change them and they will regenerate. No magic files or settings that no one knows where they are.

## Continuous Integration
Ensures master branch is always "green". A good amount of infrastructure goes into this. Show Quickbuild?
  * Can run unit tests too, also have checklists for reviews.

# Fuzzing
Main components:
  * Any payload responses from firmware, no matter how bad, should not cause us to buffer over-read / overflow. 

# Preventable/Predictable bugs 
  * Backwards compatibility and forwards compatibility
    * If something is optional, are you testing that it is able to be optional?
    * 


# Really Bad Code
