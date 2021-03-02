distFlow comes with a Make file which creates three releases. The nodes are named runner1, runner2 and runner3 respectively. Additional nodes can be configured in a similar fashion.

To create a release for a 3 node minimal system for the purpose of development, use the command `make devrel`.

This will make dev1, dev2 and dev3. These nodes are shipped with configurations which contain their node names and other properties required by the Erlang VM.

To execute a specification, you need to start the nodes. It is possible to start a subset of the total nodes if the task specification only needs to be executed on that subset. To start runner1, use `make dev1-console`. Similarly for the other nodes too.

After the nodes are up, an erlang console should be available. This is where you communicate with the entire system. Use the following command to execute a specification.
`task_runner:runtask(<PATH TO THE YAML DOCUMENT>).`

Thats it, you are ready to fiddle around now.