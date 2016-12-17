Attempting to train the net on the entire 20 tasks all together.  After preparing the tfrecords dataset, the code runs fine until trying to save to Tensorboard.  



```> ``INFO:tensorflow:Using config: {'task': 0, 'save_summary_steps': 600, 'keep_checkpoint_max': 1, '_is_chief': True, 'save_checkpoints_secs': 600, 'evaluation_master': '', 'tf_config': gpu_options {``
  ``per_process_gpu_memory_fraction: 0.33``
``}``
``log_device_placement: true``
``, 'master': '', 'keep_checkpoint_every_n_hours': 1, '_job_name': None, 'cluster_spec': None, 'tf_random_seed': 1, 'num_ps_replicas': 0}``
``WARNING:tensorflow:parser_num_threads is deprecated, it will be removed onSept 3 2016``
``INFO:tensorflow:Setting feature info to {'query': TensorSignature(dtype=tf.int64, shape=TensorShape([Dimension(None), Dimension(1), Dimension(12)]), is_sparse=False), 'story': TensorSignature(dtype=tf.int64, shape=TensorShape([Dimension(None), Dimension(130), Dimension(12)]), is_sparse=False)}``
``INFO:tensorflow:Setting targets info to TensorSignature(dtype=tf.int64, shape=TensorShape([Dimension(None)]), is_sparse=False)``
``INFO:tensorflow:Create CheckpointSaverHook``
``I tensorflow/stream_executor/cuda/cuda_gpu_executor.cc:925] successful NUMA node read from SysFS had negative value (-1), but there must be at least one NUMA node, so returning NUMA node zero``
``I tensorflow/core/common_runtime/gpu/gpu_device.cc:951] Found device 0 with properties: ``
``name: GeForce GTX 1080``
``major: 6 minor: 1 memoryClockRate (GHz) 1.7335``
``pciBusID 0000:02:00.0``
``Total memory: 7.92GiB``
``Free memory: 7.81GiB``
``I tensorflow/core/common_runtime/gpu/gpu_device.cc:972] DMA: 0 ``
``I tensorflow/core/common_runtime/gpu/gpu_device.cc:982] 0:   Y ``
``I tensorflow/core/common_runtime/gpu/gpu_device.cc:1041] Creating TensorFlow device (/gpu:0) -> (device: 0, name: GeForce GTX 1080, pci bus id: 0000:02:00.0)``
``W tensorflow/core/framework/op_kernel.cc:968] Invalid argument: Name: <unknown>, Key: query, Index: 0.  Number of int64 values != expected.  Values size: 8 but output shape: [1,12]``
``INFO:tensorflow:Error reported to Coordinator: <class 'tensorflow.python.framework.errors.InvalidArgumentError'>, Name: <unknown>, Key: query, Index: 0.  Number of int64 values != expected.  Values size: 8 but output shape: [1,12]``
	 ``[[Node: dequeue_record_examples/ParseExample/ParseExample = ParseExample[Ndense=3, Nsparse=0, Tdense=[DT_INT64, DT_INT64, DT_INT64], dense_shapes=[[], [1,12], [130,12]], sparse_types=[], _device="/job:localhost/replica:0/task:0/cpu:0"](dequeue_record_examples:1, dequeue_record_examples/ParseExample/ParseExample/names, dequeue_record_examples/ParseExample/ParseExample/dense_keys_0, dequeue_record_examples/ParseExample/ParseExample/dense_keys_1, dequeue_record_examples/ParseExample/ParseExample/dense_keys_2, dequeue_record_examples/ParseExample/Const, dequeue_record_examples/ParseExample/Const_1, dequeue_record_examples/ParseExample/Const_2)]]``

``Caused by op u'dequeue_record_examples/ParseExample/ParseExample', defined at:``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/runpy.py", line 174, in _run_module_as_main``
    ``"__main__", fname, loader, pkg_name)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/runpy.py", line 72, in _run_code``
    ``exec code in run_globals``
  ``File "/home/sysop/Dropbox/x/recurrent-entity-networks/entity_networks/main.py", line 103, in <module>``
    ``tf.app.run()``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/python/platform/app.py", line 30, in run``
    ``sys.exit(main(sys.argv[:1] + flags_passthrough))``
  ``File "/home/sysop/Dropbox/x/recurrent-entity-networks/entity_networks/main.py", line 100, in main``
    ``experiment.train_and_evaluate()``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/contrib/learn/python/learn/experiment.py", line 295, in train_and_evaluate``
    ``self.train(delay_secs=0)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/contrib/learn/python/learn/experiment.py", line 156, in train``
    ``monitors=self._train_monitors)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/contrib/learn/python/learn/estimators/estimator.py", line 333, in fit``
    ``max_steps=max_steps)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/contrib/learn/python/learn/estimators/estimator.py", line 660, in _train_model``
    ``features, targets = input_fn()``
  ``File "entity_networks/dataset.py", line 44, in input_fn``
    ``num_epochs=num_epochs)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/contrib/learn/python/learn/learn_io/graph_io.py", line 506, in read_batch_record_features``
    ``parser_num_threads=parser_num_threads, name=name)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/contrib/learn/python/learn/learn_io/graph_io.py", line 466, in read_batch_features``
    ``parse_fn=parse_fn, name=name)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/contrib/learn/python/learn/learn_io/graph_io.py", line 298, in read_keyed_batch_features``
    ``feature_map = parsing_ops.parse_example(examples, features)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/python/ops/parsing_ops.py", line 307, in parse_example``
    ``dense_types, dense_defaults, dense_shapes, name)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/python/ops/parsing_ops.py", line 405, in _parse_example_raw``
    ``name=name)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/python/ops/gen_parsing_ops.py", line 165, in _parse_example``
    ``dense_shapes=dense_shapes, name=name)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/python/framework/op_def_library.py", line 749, in apply_op``
    ``op_def=op_def)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/python/framework/ops.py", line 2380, in create_op``
    ``original_op=self._default_original_op, op_def=op_def)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/python/framework/ops.py", line 1298, in __init__``
    ``self._traceback = _extract_stack()``

``InvalidArgumentError (see above for traceback): Name: <unknown>, Key: query, Index: 0.  Number of int64 values != expected.  Values size: 8 but output shape: [1,12]``
	 ``[[Node: dequeue_record_examples/ParseExample/ParseExample = ParseExample[Ndense=3, Nsparse=0, Tdense=[DT_INT64, DT_INT64, DT_INT64], dense_shapes=[[], [1,12], [130,12]], sparse_types=[], _device="/job:localhost/replica:0/task:0/cpu:0"](dequeue_record_examples:1, dequeue_record_examples/ParseExample/ParseExample/names, dequeue_record_examples/ParseExample/ParseExample/dense_keys_0, dequeue_record_examples/ParseExample/ParseExample/dense_keys_1, dequeue_record_examples/ParseExample/ParseExample/dense_keys_2, dequeue_record_examples/ParseExample/Const, dequeue_record_examples/ParseExample/Const_1, dequeue_record_examples/ParseExample/Const_2)]]``

``W tensorflow/core/framework/op_kernel.cc:968] Invalid argument: Name: <unknown>, Key: query, Index: 0.  Number of int64 values != expected.  Values size: 8 but output shape: [1,12]``
``W tensorflow/core/framework/op_kernel.cc:968] Out of range: FIFOQueue '_3_dequeue_record_examples/fifo_queue' is closed and has insufficient elements (requested 1, current size 0)``
	 ``[[Node: dequeue_record_examples/fifo_queue_Dequeue = QueueDequeue[_class=["loc:@dequeue_record_examples/fifo_queue"], component_types=[DT_INT64, DT_INT64, DT_INT64, DT_STRING], timeout_ms=-1, _device="/job:localhost/replica:0/task:0/cpu:0"](dequeue_record_examples/fifo_queue)]]``
``W tensorflow/core/framework/op_kernel.cc:968] Out of range: FIFOQueue '_3_dequeue_record_examples/fifo_queue' is closed and has insufficient elements (requested 1, current size 0)``
	 ``[[Node: dequeue_record_examples/fifo_queue_Dequeue = QueueDequeue[_class=["loc:@dequeue_record_examples/fifo_queue"], component_types=[DT_INT64, DT_INT64, DT_INT64, DT_STRING], timeout_ms=-1, _device="/job:localhost/replica:0/task:0/cpu:0"](dequeue_record_examples/fifo_queue)]]``
``W tensorflow/core/framework/op_kernel.cc:968] Out of range: FIFOQueue '_3_dequeue_record_examples/fifo_queue' is closed and has insufficient elements (requested 1, current size 0)``
	 ``[[Node: dequeue_record_examples/fifo_queue_Dequeue = QueueDequeue[_class=["loc:@dequeue_record_examples/fifo_queue"], component_types=[DT_INT64, DT_INT64, DT_INT64, DT_STRING], timeout_ms=-1, _device="/job:localhost/replica:0/task:0/cpu:0"](dequeue_record_examples/fifo_queue)]]``
``W tensorflow/core/framework/op_kernel.cc:968] Out of range: FIFOQueue '_3_dequeue_record_examples/fifo_queue' is closed and has insufficient elements (requested 1, current size 0)``
	 ``[[Node: dequeue_record_examples/fifo_queue_Dequeue = QueueDequeue[_class=["loc:@dequeue_record_examples/fifo_queue"], component_types=[DT_INT64, DT_INT64, DT_INT64, DT_STRING], timeout_ms=-1, _device="/job:localhost/replica:0/task:0/cpu:0"](dequeue_record_examples/fifo_queue)]]``
``INFO:tensorflow:Saving checkpoints for 0 into /home/sysop/x/recurrent-entity-networks/logs/all_10k/1481984846/model.ckpt.``
``Traceback (most recent call last):``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/runpy.py", line 174, in _run_module_as_main``
    ``"__main__", fname, loader, pkg_name)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/runpy.py", line 72, in _run_code``
    ``exec code in run_globals``
  ``File "/home/sysop/Dropbox/x/recurrent-entity-networks/entity_networks/main.py", line 103, in <module>``
    ``tf.app.run()``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/python/platform/app.py", line 30, in run``
    ``sys.exit(main(sys.argv[:1] + flags_passthrough))``
  ``File "/home/sysop/Dropbox/x/recurrent-entity-networks/entity_networks/main.py", line 100, in main``
    ``experiment.train_and_evaluate()``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/contrib/learn/python/learn/experiment.py", line 295, in train_and_evaluate``
    ``self.train(delay_secs=0)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/contrib/learn/python/learn/experiment.py", line 156, in train``
    ``monitors=self._train_monitors)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/contrib/learn/python/learn/estimators/estimator.py", line 333, in fit``
    ``max_steps=max_steps)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/contrib/learn/python/learn/estimators/estimator.py", line 708, in _train_model``
    ``max_steps=max_steps)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/contrib/learn/python/learn/graph_actions.py", line 286, in _monitored_train``
    ``return loss``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/contrib/learn/python/learn/monitored_session.py", line 384, in __exit__``
    ``self._close_internal(exception_type)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/contrib/learn/python/learn/monitored_session.py", line 414, in _close_internal``
    ``self._sess.close()``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/contrib/learn/python/learn/monitored_session.py", line 483, in close``
    ``self._sess.close()``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/contrib/learn/python/learn/monitored_session.py", line 558, in close``
    ``self._coord.join()``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/python/training/coordinator.py", line 386, in join``
    ``six.reraise(*self._exc_info_to_raise)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/python/training/queue_runner.py", line 225, in _run``
    ``sess.run(enqueue_op)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/python/client/session.py", line 717, in run``
    ``run_metadata_ptr)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/python/client/session.py", line 915, in _run``
    ``feed_dict_string, options, run_metadata)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/python/client/session.py", line 965, in _do_run``
    ``target_list, options, run_metadata)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/python/client/session.py", line 985, in _do_call``
    ``raise type(e)(node_def, op, message)``
``tensorflow.python.framework.errors.InvalidArgumentError: Name: <unknown>, Key: query, Index: 0.  Number of int64 values != expected.  Values size: 8 but output shape: [1,12]``
	 ``[[Node: dequeue_record_examples/ParseExample/ParseExample = ParseExample[Ndense=3, Nsparse=0, Tdense=[DT_INT64, DT_INT64, DT_INT64], dense_shapes=[[], [1,12], [130,12]], sparse_types=[], _device="/job:localhost/replica:0/task:0/cpu:0"](dequeue_record_examples:1, dequeue_record_examples/ParseExample/ParseExample/names, dequeue_record_examples/ParseExample/ParseExample/dense_keys_0, dequeue_record_examples/ParseExample/ParseExample/dense_keys_1, dequeue_record_examples/ParseExample/ParseExample/dense_keys_2, dequeue_record_examples/ParseExample/Const, dequeue_record_examples/ParseExample/Const_1, dequeue_record_examples/ParseExample/Const_2)]]``

``Caused by op u'dequeue_record_examples/ParseExample/ParseExample', defined at:``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/runpy.py", line 174, in _run_module_as_main``
    ``"__main__", fname, loader, pkg_name)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/runpy.py", line 72, in _run_code``
    ``exec code in run_globals``
  ``File "/home/sysop/Dropbox/x/recurrent-entity-networks/entity_networks/main.py", line 103, in <module>``
    ``tf.app.run()``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/python/platform/app.py", line 30, in run``
    ``sys.exit(main(sys.argv[:1] + flags_passthrough))``
  ``File "/home/sysop/Dropbox/x/recurrent-entity-networks/entity_networks/main.py", line 100, in main``
    ``experiment.train_and_evaluate()``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/contrib/learn/python/learn/experiment.py", line 295, in train_and_evaluate``
    ``self.train(delay_secs=0)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/contrib/learn/python/learn/experiment.py", line 156, in train``
    ``monitors=self._train_monitors)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/contrib/learn/python/learn/estimators/estimator.py", line 333, in fit``
    ``max_steps=max_steps)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/contrib/learn/python/learn/estimators/estimator.py", line 660, in _train_model``
    ``features, targets = input_fn()``
  ``File "entity_networks/dataset.py", line 44, in input_fn``
    ``num_epochs=num_epochs)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/contrib/learn/python/learn/learn_io/graph_io.py", line 506, in read_batch_record_features``
    ``parser_num_threads=parser_num_threads, name=name)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/contrib/learn/python/learn/learn_io/graph_io.py", line 466, in read_batch_features``
    ``parse_fn=parse_fn, name=name)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/contrib/learn/python/learn/learn_io/graph_io.py", line 298, in read_keyed_batch_features``
    ``feature_map = parsing_ops.parse_example(examples, features)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/python/ops/parsing_ops.py", line 307, in parse_example``
    ``dense_types, dense_defaults, dense_shapes, name)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/python/ops/parsing_ops.py", line 405, in _parse_example_raw``
    ``name=name)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/python/ops/gen_parsing_ops.py", line 165, in _parse_example``
    ``dense_shapes=dense_shapes, name=name)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/python/framework/op_def_library.py", line 749, in apply_op``
    ``op_def=op_def)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/python/framework/ops.py", line 2380, in create_op``
    ``original_op=self._default_original_op, op_def=op_def)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/python/framework/ops.py", line 1298, in __init__``
    ``self._traceback = _extract_stack()``

``InvalidArgumentError (see above for traceback): Name: <unknown>, Key: query, Index: 0.  Number of int64 values != expected.  Values size: 8 but output shape: [1,12]``
	 ``[[Node: dequeue_record_examples/ParseExample/ParseExample = ParseExample[Ndense=3, Nsparse=0, Tdense=[DT_INT64, DT_INT64, DT_INT64], dense_shapes=[[], [1,12], [130,12]], sparse_types=[], _device="/job:localhost/replica:0/task:0/cpu:0"](dequeue_record_examples:1, dequeue_record_examples/ParseExample/ParseExample/names, dequeue_record_examples/ParseExample/ParseExample/dense_keys_0, dequeue_record_examples/ParseExample/ParseExample/dense_keys_1, dequeue_record_examples/ParseExample/ParseExample/dense_keys_2, dequeue_record_examples/ParseExample/Const, dequeue_record_examples/ParseExample/Const_1, dequeue_record_examples/ParseExample/Const_2)]]``

``Running /home/sysop/x/recurrent-entity-networks/datasets/processed/all_excl3_10k.json with seed 1...``
``I tensorflow/stream_executor/dso_loader.cc:111] successfully opened CUDA library libcublas.so locally``
``I tensorflow/stream_executor/dso_loader.cc:111] successfully opened CUDA library libcudnn.so locally``
``I tensorflow/stream_executor/dso_loader.cc:111] successfully opened CUDA library libcufft.so locally``
``I tensorflow/stream_executor/dso_loader.cc:111] successfully opened CUDA library libcuda.so.1 locally``
``I tensorflow/stream_executor/dso_loader.cc:111] successfully opened CUDA library libcurand.so locally``
``INFO:tensorflow:Using config: {'task': 0, 'save_summary_steps': 600, 'keep_checkpoint_max': 1, '_is_chief': True, 'save_checkpoints_secs': 600, 'evaluation_master': '', 'tf_config': gpu_options {``
  ``per_process_gpu_memory_fraction: 0.33``
``}``
``log_device_placement: true``
``, 'master': '', 'keep_checkpoint_every_n_hours': 1, '_job_name': None, 'cluster_spec': None, 'tf_random_seed': 1, 'num_ps_replicas': 0}``
``WARNING:tensorflow:parser_num_threads is deprecated, it will be removed onSept 3 2016``
``INFO:tensorflow:Setting feature info to {'query': TensorSignature(dtype=tf.int64, shape=TensorShape([Dimension(None), Dimension(1), Dimension(12)]), is_sparse=False), 'story': TensorSignature(dtype=tf.int64, shape=TensorShape([Dimension(None), Dimension(70), Dimension(12)]), is_sparse=False)}``
``INFO:tensorflow:Setting targets info to TensorSignature(dtype=tf.int64, shape=TensorShape([Dimension(None)]), is_sparse=False)``
``INFO:tensorflow:Create CheckpointSaverHook``
``I tensorflow/stream_executor/cuda/cuda_gpu_executor.cc:925] successful NUMA node read from SysFS had negative value (-1), but there must be at least one NUMA node, so returning NUMA node zero``
``I tensorflow/core/common_runtime/gpu/gpu_device.cc:951] Found device 0 with properties: ``
``name: GeForce GTX 1080``
``major: 6 minor: 1 memoryClockRate (GHz) 1.7335``
``pciBusID 0000:02:00.0``
``Total memory: 7.92GiB``
``Free memory: 7.81GiB``
``I tensorflow/core/common_runtime/gpu/gpu_device.cc:972] DMA: 0 ``
``I tensorflow/core/common_runtime/gpu/gpu_device.cc:982] 0:   Y ``
``I tensorflow/core/common_runtime/gpu/gpu_device.cc:1041] Creating TensorFlow device (/gpu:0) -> (device: 0, name: GeForce GTX 1080, pci bus id: 0000:02:00.0)``
``W tensorflow/core/framework/op_kernel.cc:968] Invalid argument: Name: <unknown>, Key: query, Index: 0.  Number of int64 values != expected.  Values size: 8 but output shape: [1,12]``
``W tensorflow/core/framework/op_kernel.cc:968] Invalid argument: Name: <unknown>, Key: query, Index: 0.  Number of int64 values != expected.  Values size: 8 but output shape: [1,12]``
``INFO:tensorflow:Error reported to Coordinator: <class 'tensorflow.python.framework.errors.InvalidArgumentError'>, Name: <unknown>, Key: query, Index: 0.  Number of int64 values != expected.  Values size: 8 but output shape: [1,12]``
	 ``[[Node: dequeue_record_examples/ParseExample/ParseExample = ParseExample[Ndense=3, Nsparse=0, Tdense=[DT_INT64, DT_INT64, DT_INT64], dense_shapes=[[], [1,12], [70,12]], sparse_types=[], _device="/job:localhost/replica:0/task:0/cpu:0"](dequeue_record_examples:1, dequeue_record_examples/ParseExample/ParseExample/names, dequeue_record_examples/ParseExample/ParseExample/dense_keys_0, dequeue_record_examples/ParseExample/ParseExample/dense_keys_1, dequeue_record_examples/ParseExample/ParseExample/dense_keys_2, dequeue_record_examples/ParseExample/Const, dequeue_record_examples/ParseExample/Const_1, dequeue_record_examples/ParseExample/Const_2)]]``

``Caused by op u'dequeue_record_examples/ParseExample/ParseExample', defined at:``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/runpy.py", line 174, in _run_module_as_main``
    ``"__main__", fname, loader, pkg_name)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/runpy.py", line 72, in _run_code``
    ``exec code in run_globals``
  ``File "/home/sysop/Dropbox/x/recurrent-entity-networks/entity_networks/main.py", line 103, in <module>``
    ``tf.app.run()``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/python/platform/app.py", line 30, in run``
    ``sys.exit(main(sys.argv[:1] + flags_passthrough))``
  ``File "/home/sysop/Dropbox/x/recurrent-entity-networks/entity_networks/main.py", line 100, in main``
    ``experiment.train_and_evaluate()``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/contrib/learn/python/learn/experiment.py", line 295, in train_and_evaluate``
    ``self.train(delay_secs=0)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/contrib/learn/python/learn/experiment.py", line 156, in train``
    ``monitors=self._train_monitors)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/contrib/learn/python/learn/estimators/estimator.py", line 333, in fit``
    ``max_steps=max_steps)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/contrib/learn/python/learn/estimators/estimator.py", line 660, in _train_model``
    ``features, targets = input_fn()``
  ``File "entity_networks/dataset.py", line 44, in input_fn``
    ``num_epochs=num_epochs)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/contrib/learn/python/learn/learn_io/graph_io.py", line 506, in read_batch_record_features``
    ``parser_num_threads=parser_num_threads, name=name)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/contrib/learn/python/learn/learn_io/graph_io.py", line 466, in read_batch_features``
    ``parse_fn=parse_fn, name=name)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/contrib/learn/python/learn/learn_io/graph_io.py", line 298, in read_keyed_batch_features``
    ``feature_map = parsing_ops.parse_example(examples, features)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/python/ops/parsing_ops.py", line 307, in parse_example``
    ``dense_types, dense_defaults, dense_shapes, name)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/python/ops/parsing_ops.py", line 405, in _parse_example_raw``
    ``name=name)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/python/ops/gen_parsing_ops.py", line 165, in _parse_example``
    ``dense_shapes=dense_shapes, name=name)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/python/framework/op_def_library.py", line 749, in apply_op``
    ``op_def=op_def)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/python/framework/ops.py", line 2380, in create_op``
    ``original_op=self._default_original_op, op_def=op_def)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/python/framework/ops.py", line 1298, in __init__``
    ``self._traceback = _extract_stack()``

``InvalidArgumentError (see above for traceback): Name: <unknown>, Key: query, Index: 0.  Number of int64 values != expected.  Values size: 8 but output shape: [1,12]``
	 ``[[Node: dequeue_record_examples/ParseExample/ParseExample = ParseExample[Ndense=3, Nsparse=0, Tdense=[DT_INT64, DT_INT64, DT_INT64], dense_shapes=[[], [1,12], [70,12]], sparse_types=[], _device="/job:localhost/replica:0/task:0/cpu:0"](dequeue_record_examples:1, dequeue_record_examples/ParseExample/ParseExample/names, dequeue_record_examples/ParseExample/ParseExample/dense_keys_0, dequeue_record_examples/ParseExample/ParseExample/dense_keys_1, dequeue_record_examples/ParseExample/ParseExample/dense_keys_2, dequeue_record_examples/ParseExample/Const, dequeue_record_examples/ParseExample/Const_1, dequeue_record_examples/ParseExample/Const_2)]]``

``W tensorflow/core/framework/op_kernel.cc:968] Out of range: FIFOQueue '_1_dequeue_record_examples/fifo_queue' is closed and has insufficient elements (requested 1, current size 0)``
	 ``[[Node: dequeue_record_examples/fifo_queue_Dequeue = QueueDequeue[_class=["loc:@dequeue_record_examples/fifo_queue"], component_types=[DT_INT64, DT_INT64, DT_INT64, DT_STRING], timeout_ms=-1, _device="/job:localhost/replica:0/task:0/cpu:0"](dequeue_record_examples/fifo_queue)]]``
``W tensorflow/core/framework/op_kernel.cc:968] Out of range: FIFOQueue '_1_dequeue_record_examples/fifo_queue' is closed and has insufficient elements (requested 1, current size 0)``
	 ``[[Node: dequeue_record_examples/fifo_queue_Dequeue = QueueDequeue[_class=["loc:@dequeue_record_examples/fifo_queue"], component_types=[DT_INT64, DT_INT64, DT_INT64, DT_STRING], timeout_ms=-1, _device="/job:localhost/replica:0/task:0/cpu:0"](dequeue_record_examples/fifo_queue)]]``
``INFO:tensorflow:Saving checkpoints for 0 into /home/sysop/x/recurrent-entity-networks/logs/all_excl3_10k/1481984904/model.ckpt.``
``Traceback (most recent call last):``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/runpy.py", line 174, in _run_module_as_main``
    ``"__main__", fname, loader, pkg_name)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/runpy.py", line 72, in _run_code``
    ``exec code in run_globals``
  ``File "/home/sysop/Dropbox/x/recurrent-entity-networks/entity_networks/main.py", line 103, in <module>``
    ``tf.app.run()``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/python/platform/app.py", line 30, in run``
    ``sys.exit(main(sys.argv[:1] + flags_passthrough))``
  ``File "/home/sysop/Dropbox/x/recurrent-entity-networks/entity_networks/main.py", line 100, in main``
    ``experiment.train_and_evaluate()``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/contrib/learn/python/learn/experiment.py", line 295, in train_and_evaluate``
    ``self.train(delay_secs=0)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/contrib/learn/python/learn/experiment.py", line 156, in train``
    ``monitors=self._train_monitors)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/contrib/learn/python/learn/estimators/estimator.py", line 333, in fit``
    ``max_steps=max_steps)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/contrib/learn/python/learn/estimators/estimator.py", line 708, in _train_model``
    ``max_steps=max_steps)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/contrib/learn/python/learn/graph_actions.py", line 286, in _monitored_train``
    ``return loss``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/contrib/learn/python/learn/monitored_session.py", line 384, in __exit__``
    ``self._close_internal(exception_type)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/contrib/learn/python/learn/monitored_session.py", line 414, in _close_internal``
    ``self._sess.close()``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/contrib/learn/python/learn/monitored_session.py", line 483, in close``
    ``self._sess.close()``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/contrib/learn/python/learn/monitored_session.py", line 558, in close``
    ``self._coord.join()``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/python/training/coordinator.py", line 386, in join``
    ``six.reraise(*self._exc_info_to_raise)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/python/training/queue_runner.py", line 225, in _run``
    ``sess.run(enqueue_op)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/python/client/session.py", line 717, in run``
    ``run_metadata_ptr)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/python/client/session.py", line 915, in _run``
    ``feed_dict_string, options, run_metadata)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/python/client/session.py", line 965, in _do_run``
    ``target_list, options, run_metadata)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/python/client/session.py", line 985, in _do_call``
    ``raise type(e)(node_def, op, message)``
``tensorflow.python.framework.errors.InvalidArgumentError: Name: <unknown>, Key: query, Index: 0.  Number of int64 values != expected.  Values size: 8 but output shape: [1,12]``
	 ``[[Node: dequeue_record_examples/ParseExample/ParseExample = ParseExample[Ndense=3, Nsparse=0, Tdense=[DT_INT64, DT_INT64, DT_INT64], dense_shapes=[[], [1,12], [70,12]], sparse_types=[], _device="/job:localhost/replica:0/task:0/cpu:0"](dequeue_record_examples:1, dequeue_record_examples/ParseExample/ParseExample/names, dequeue_record_examples/ParseExample/ParseExample/dense_keys_0, dequeue_record_examples/ParseExample/ParseExample/dense_keys_1, dequeue_record_examples/ParseExample/ParseExample/dense_keys_2, dequeue_record_examples/ParseExample/Const, dequeue_record_examples/ParseExample/Const_1, dequeue_record_examples/ParseExample/Const_2)]]``

``Caused by op u'dequeue_record_examples/ParseExample/ParseExample', defined at:``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/runpy.py", line 174, in _run_module_as_main``
    ``"__main__", fname, loader, pkg_name)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/runpy.py", line 72, in _run_code``
    ``exec code in run_globals``
  ``File "/home/sysop/Dropbox/x/recurrent-entity-networks/entity_networks/main.py", line 103, in <module>``
    ``tf.app.run()``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/python/platform/app.py", line 30, in run``
    ``sys.exit(main(sys.argv[:1] + flags_passthrough))``
  ``File "/home/sysop/Dropbox/x/recurrent-entity-networks/entity_networks/main.py", line 100, in main``
    ``experiment.train_and_evaluate()``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/contrib/learn/python/learn/experiment.py", line 295, in train_and_evaluate``
    ``self.train(delay_secs=0)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/contrib/learn/python/learn/experiment.py", line 156, in train``
    ``monitors=self._train_monitors)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/contrib/learn/python/learn/estimators/estimator.py", line 333, in fit``
    ``max_steps=max_steps)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/contrib/learn/python/learn/estimators/estimator.py", line 660, in _train_model``
    ``features, targets = input_fn()``
  ``File "entity_networks/dataset.py", line 44, in input_fn``
    ``num_epochs=num_epochs)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/contrib/learn/python/learn/learn_io/graph_io.py", line 506, in read_batch_record_features``
    ``parser_num_threads=parser_num_threads, name=name)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/contrib/learn/python/learn/learn_io/graph_io.py", line 466, in read_batch_features``
    ``parse_fn=parse_fn, name=name)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/contrib/learn/python/learn/learn_io/graph_io.py", line 298, in read_keyed_batch_features``
    ``feature_map = parsing_ops.parse_example(examples, features)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/python/ops/parsing_ops.py", line 307, in parse_example``
    ``dense_types, dense_defaults, dense_shapes, name)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/python/ops/parsing_ops.py", line 405, in _parse_example_raw``
    ``name=name)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/python/ops/gen_parsing_ops.py", line 165, in _parse_example``
    ``dense_shapes=dense_shapes, name=name)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/python/framework/op_def_library.py", line 749, in apply_op``
    ``op_def=op_def)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/python/framework/ops.py", line 2380, in create_op``
    ``original_op=self._default_original_op, op_def=op_def)``
  ``File "/home/sysop/anaconda2/envs/tf/lib/python2.7/site-packages/tensorflow/python/framework/ops.py", line 1298, in __init__``
    ``self._traceback = _extract_stack()``

``InvalidArgumentError (see above for traceback): Name: <unknown>, Key: query, Index: 0.  Number of int64 values != expected.  Values size: 8 but output shape: [1,12]``
	 ``[[Node: dequeue_record_examples/ParseExample/ParseExample = ParseExample[Ndense=3, Nsparse=0, Tdense=[DT_INT64, DT_INT64, DT_INT64], dense_shapes=[[], [1,12], [70,12]], sparse_types=[], _device="/job:localhost/replica:0/task:0/cpu:0"](dequeue_record_examples:1, dequeue_record_examples/ParseExample/ParseExample/names, dequeue_record_examples/ParseExample/ParseExample/dense_keys_0, dequeue_record_examples/ParseExample/ParseExample/dense_keys_1, dequeue_record_examples/ParseExample/ParseExample/dense_keys_2, dequeue_record_examples/ParseExample/Const, dequeue_record_examples/ParseExample/Const_1, dequeue_record_examples/ParseExample/Const_2)]]``
```