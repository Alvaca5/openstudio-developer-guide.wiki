# Code Editor / IDE:
In case of no budgets we recomend to use Visual Studio Code. It is a simple code editor, but we can install different extensions to emulate an IDE (it will not be as good as those, but really similar). We recommend the following extensions:
* rubocop
* solargraph-ruby
* unit-test-ruby-explorer

# External Code:
## Gems
###  openstudio-standards
(last update 0.5.0) Standard configurations for ASHRAE 90.1 simulations. It includes for 2010 (LEED v4.0) and 2016 (LEED v4.1)

## Default gems folder
Use these folder to analyze gems code in order to add it to your plugin code.
* **openstudio-standards** (0.4.0):
C:\Users\%USERNAME%\AppData\Roaming\SketchUp\SketchUp %SKETCHUP_VERSION%\SketchUp\Gems64\gems\openstudio-standards-0.4.0\lib

# Production Code:
## Encapsulation
It is recomended you encapsulate openstudio code in order to prevent future changes in openstudio API. In order to do it we recommend you yo create an encapsulator class for each openstudio class. For example:
* Space.new(os_space): where os_space is the main openstudio object

In this structure you can add functionality to openstudio classes without any risk.