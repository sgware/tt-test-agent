# Tandem Tales Test Agent

A simple [Tandem Tales](https://sgware.github.io/tt) agent that can play any
world in either role. It instantly makes random choices and always agrees to
proposed actions.

## Download and Documentation

This library is written in pure Java and depends on the
[Tandem Tales Java client library](https://github.com/sgware/tt-client-java).
You can download a [pre-built JAR](build/jar) with with the dependencies
included.

You can build this project from source using [Maven](https://maven.apache.org/):
```
git clone https://github.com/sgware/tt-test-agent.git
cd tt-test-agent
mvn clean install
```

The [JavaDoc API is here](https://sgware.github.io/tt-test-agent).

# Usage

Assuming you are in the project root directory, you can can display the agent's
help message like this:
```
java -jar build/jar/tt-test-agent.jar -help
```

You can start the agent like this:
```
java -jar build/jar/tt-test-agent.jar
```

You can explicitly set the agent's URL and port number. The `-password` flag
will cause the agent to prompt you to type a password before it starts.
```
java -jar build/jar/tt-test-agent.jar -url tandemtales.net -port 9005 -password
```

If you set the URL, port, or password explicitly when starting the agent, those
values will be used. If you do not set them, the agent will attempt to read them
from
(environment variables)[https://sgware.com/tt-client-java/edu/uky/cs/nil/tt/Client.html].
If they are not present, the agent will use the default values of `localhost`,
`9005`, and `null` respectively.

## Ownership and License

Tandem Tales and this project were originally developed by Stephen G. Ware PhD,
Associate Professor of Computer Science at the University of Kentucky in 2026.
Development of this software was sponsored in part by a grant from the US
National Science Foundation, #2145153.

This project is released under the
[General Public License version 3.0](https://www.gnu.org/licenses/gpl-3.0.en.html).
In short, this means you are free to download, use, modify, and redistribute
this software as long as you continue to acknowledge the original copyright
holders and as long as you make the software that you create with this library
freely and publicly available under a similar license.

See the license file for full details. The University of Kentucky retains all
rights not specifically granted.

This license allows you to use this software in commercial projects, but only if
you also release your project under a compatible open source license. If you
want to use this software in a project that is not open source, exceptions can
be granted by the copyright holders. Contact the University of Kentucky Office
of Technology Commercialization at otcinfo@uky.edu to discuss licensing this
software for other kinds of projects.

## Version History

- Version 1.0.0: First public release.