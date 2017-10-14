# Actors
The general idea follows:

* `forex` manages the evolutionary process and maintains a population of EAs;
* fitness evaluation is left to `metatrader`;
* `driver.py` does the dirty job of coordinating `forex` and `metatrader`.

Both the `forex` executable and the `driver.py` script keep polling the shared folder till specific files arrive (and remove them as soon as possible).

The sequence and activity diagram of the forex-engine / driver.py / Metatrader system follows:

![Sequence diagram for Vita/driver.py/Metatrader][05]

[![Activity diagram for Vita and driver.py][06]][06]

Polling isn't the most efficient approach but it doesn't require OS-specific libraries and, considering backtesting times, it isn't as bad as it seems.

The state diagram of the `driver.py` subsystem has some more details:

[![State diagram for the driver.py subsystem][07]][07]

[05]: img/forex05.png "Sequence diagram of forex executable / driver.py script"
[06]: img/forex06.png "Activity diagram of vita-forex subsystem"
[07]: img/forex07.png "State diagram for the driver.py subsystem"