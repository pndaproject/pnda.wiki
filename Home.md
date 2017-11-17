# Proposal: Flink on PNDA

## What's Flink and why?

* https://flink.apache.org/index.html
* Flink would run as an application layer cluster on top of the platform (a bit like H20)
* https://ci.apache.org/projects/flink/flink-docs-release-1.3/quickstart/setup_quickstart.html
* Get the code from https://github.com/apache/flink

## Jupyter

Prototyping and exploration using Flink instead of Spark

### Can/should/how would you code Flink in Jupyter?

* In order to support Flink on Jupyter you will need something like "flink-kernels". 
* Flink interpreter is available on Zeppelin

### Languages supported? 

* Java and Scala examples (https://ci.apache.org/projects/flink/flink-docs-release-1.3/examples/)
* Python (https://ci.apache.org/projects/flink/flink-docs-release-1.2/dev/batch/python.html)
* Python examples (https://github.com/wdm0006/flink-python-examples)

## Deployment Manager

* Add support for deploying and tracking a Flink application as a 'component'
* Do we run the Flink cluster on-demand or all the time?

## Platform tests

* How to check that Flink is running properly?
* What metrics do we want to generate?
    * Flink core metrics (https://github.com/apache/flink/tree/master/flink-metrics)
    * Flink application metrics reporting (http://mnxfst.tumblr.com/post/136539620407/receiving-metrics-from-apache-flink-applications)

## Console

* What kind of visual representation should Flink have?
* Does it need configuration via a special page?
* Does the console need something to start the Flink cluster?

## Configuration

* What things are reasonably variable at PNDA creation time?
* What things might you want to change 

## Integration

* Integration points or adaptors that it would make sense to support from day 1?
* Flink YARN integration (https://ci.apache.org/projects/flink/flink-docs-release-1.3/setup/yarn_setup.

## Data management

* What does Flink generate that might need cleaning up or managing?

## Logging

* What logs does Flink or Flink apps generate?

## Platform libraries

* What out of the box support is reasonable for Flink apps?

## Example applications

- Stateful continuous processing (non-batch mode) making it a different case from Spark streaming examples
- https://flink.apache.org/usecases.html

## Guide

* What do we need to add to the documentation about Flink

## Operations

* What does it mean to lose a Flink node and replace it?
* What about scaling up/down?
* Are there any obvious adjacencies like a Flink Manager that we should be adding at the same time?
- https://flink.apache.org/ecosystem.html

## License

Flink is Apache v2 https://github.com/apache/flink/blob/master/LICENSE and so compatible with PNDA



