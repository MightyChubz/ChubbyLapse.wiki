The config file was created in the very beginning at the prototyping stage of ChubbyLapse, its purpose was simple, allow for very quick and basic editing of the functions that this program works under. The desition was intentional to not use languages like JSON or XML and even INI for the fact that we wanted something that was basic and simple.

Every variable that is created in the config is inspected by name, depending on the name of the variable, the program will treat it differently. For instance, the variable `display` will tell the program what display to work with if the user has more than one, but if this is misspelled, the program will ignore it, this is also true if the variable isn't present at all, this will result is the selected display being the primary. With the naming system being built the way it is, makes itself very strict and never steps off the path with smaller names or one-letter counterparts, I.E `display = dis = d` and, until further notice, will remain that way.

***

The first and most important variable to know is `display`. As mentioned before, the `display` variable plays a role in which display to use. If this variable isn't present, it will default to 0. This variable is an `int` and will try and parse it as such.

***

The second variable is `sleep_interval`, this is used to tell the program how long it should sleep before taking another screenshot. `sleep_interval` works in milliseconds so if `sleep_interval = 250` it will result in the program taking 4 screenshots in a second. This variable will default to 250 milliseconds and is strictly an `int`.