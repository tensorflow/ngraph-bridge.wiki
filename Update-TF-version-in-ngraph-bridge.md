1. Update TF version in [README](https://github.com/tensorflow/ngraph-bridge/blob/master/README.md), 
[build_ngtf.py](https://github.com/tensorflow/ngraph-bridge/blob/master/build_ngtf.py), [configure_bazel.sh](https://github.com/tensorflow/ngraph-bridge/blob/master/configure_bazel.sh), [test_ngtf.py](https://github.com/tensorflow/ngraph-bridge/blob/master/test_ngtf.py)
2. Update all the yaml files and run-pipeline.sh file required for ci [buildkite](https://github.com/tensorflow/ngraph-bridge/tree/master/test/ci/buildkite)
3. Login to each buildkite agent listed below separately and follow these steps to build tensorflow and have a tensorflow wheel file available for ci. 

* _sudo su - buildkite-agent_
* _git clone https://github.com/tensorflow/ngraph-bridge.git_
* _./build_tf.py --tf_version <tensorflow version> --output_dir /localdisk/buildkite -agent/prebuilt_tensorflow_version_
 
Ex: _./build_tf.py --tf_version v1.14.0 --output_dir /localdisk/buildkite-agent/prebuilt_tensorflow_1_14_0_

List of current buildkite agents - https://buildkite.com/organizations/ngraph/agents
Hostnames for the agents being used right now: 
* nervana-skx30.fm.intel.com
* nervana-skx31.fm.intel.com
* nervana-skx35.fm.intel.com
* nervana-skx71.fm.intel.com
* nervana-titanxp26.fm.intel.com
