# Server

The server stores the master copies of the corpus files and project configuration settings. It collates updates from the annotation modules, runs queries, sends corpus data to the interface, and records actions reported by the interface.

# [[Annotation Modules]]

An annotation module receives a unit in [[Annotation Interchange Format]] and returns probability distributions for particular features of that unit.

A module may also provide an endpoint at which it receives units paired with the feature value selected by the user for the purpose of updating its model.

# Interface

The interface retrieves units from the server and displays them to the user. It also conveys user edits back to the server.

The interface is responsible for handling logins and user management.
