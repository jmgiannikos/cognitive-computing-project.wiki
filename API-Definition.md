# API Definition:
## Agent - Grid Environment
## Grid Environment - Logging

Metriken (Werden wie folgt in GridEnv gespeichert)
* Path length: Wird in einer Variable `path_length` gespeichert (integer werte)
* Step Count: Wird in einer Variable `step_score` gespeichert (double werte)
* Calculation time: Wird in einer Variable `calcualtion_time` gespeichert (liste von python datetime objects)
* Memory Usage: Wird in einer Variable `memory_usage` gespeichert (liste von doubles, representing KB of storage space used)

Direction (Wird wie folgt im GridEnv gespeichert)
* wird in variable `facing_direction` gespeichert (werte: NORTH, SOUTH, WEST, EAST wie sie als globale vars definiert sind)

## Pipeline - Agent
## Pipeline - Grid Environment
* `initialize_agent` erhält ein weiteres argument `agent_facing` welches die default position überschreiben kann (Tupel welches den Konventionen von NORTH, SOUTH, EAST, WEST folgt)