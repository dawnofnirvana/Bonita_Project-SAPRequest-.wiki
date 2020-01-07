An actor is a placeholder defines a theoretical user who will perform the step.<br/>
1. We first define the actors in the pool.
   - To define actors for a process:
      - select the pool and add actors
      - define(or assign from the pool) actor(s) for each lane
      - define(or assign from the lane) actor(s) for each step
      - (remember to set an initiator if the process has to be started by a person)
      - use an actor filter
      - map actors to users in the organization
2. Then apply the actor filter at the task or lane level.
   - An actor filter is a type of connector
   - Click [here](https://documentation.bonitasoft.com/bonita/7.10/creating-an-actor-filter) to see what are in an actor filter and how to create one
   - Click [here](https://documentation.bonitasoft.com/bonita/7.10/actor-filtering) to see what those built-in filters do
3. Each task that has to be taken by human should has user group assigned to itself