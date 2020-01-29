1. Update TF version in [README](https://github.com/tensorflow/ngraph-bridge/blob/master/README.md), 
[build_ngtf.py](https://github.com/tensorflow/ngraph-bridge/blob/master/build_ngtf.py), [configure_bazel.sh](https://github.com/tensorflow/ngraph-bridge/blob/master/configure_bazel.sh), [test_ngtf.py](https://github.com/tensorflow/ngraph-bridge/blob/master/test_ngtf.py)
2. Make sure that the `io_bazel_rules_closure`(here: https://github.com/tensorflow/ngraph-bridge/blob/master/bazel/WORKSPACE) is in sync with the same target in TensorFlow's WORKSPACE file(https://github.com/tensorflow/tensorflow/blob/master/WORKSPACE).
3. Update all the yaml files and run-pipeline.sh file required for ci [buildkite](https://github.com/tensorflow/ngraph-bridge/tree/master/test/ci/buildkite)
4. Login to each buildkite agent listed below separately and follow these steps to build tensorflow and have a tensorflow wheel file available for ci. 

* sudo su - buildkite-agent
* git clone https://github.com/tensorflow/ngraph-bridge.git
* ./build_tf.py --tf_version <tensorflow version> --output_dir /localdisk/buildkite-agent/prebuilt_tensorflow_version

5. Update the bazel version in Dockerfile.clang-8.ubuntu18.04 (bazel/docker/Dockerfile.clang-8.ubuntu18.04)
 
Ex: ./build_tf.py --tf_version v1.14.0 --output_dir /localdisk/buildkite-agent/prebuilt_tensorflow_1_14_0


Remember to change bazel version in buildkite

Update https://www.ngraph.ai/ to reflect the changed dependency

