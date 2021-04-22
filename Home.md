## Developer Testing

_JCF, Apr-22-2021: I originally wrote the following instructions around New Year's, when appfwk still had FakeDataProducerDAQModule and FakeDataConsumerDAQModule. As these were removed a month or two ago (their spiritual successors now being in nwqueueadapters) these instructions currently won't work_

The simplest set of tests to run are, of course, the unit tests; assuming you've got the ipm repo in your development area, performing the unit tests is done in the standard manner as described in the "Compiling and Running" instructions linked to at the top of the document. 

For integration tests, the simplest thing is to make sure that you can send data between processes on the same host. This can be checked with the `sourcecode/ipm/schema/ipm-zmqsender-job.json` and `sourcecode/ipm/schema/ipm-zmqreceiver-job.json` scripts which can be passed to `daq_application`. Note that these script make use of appfwk's `FakeDataProducerDAQModule` and `FakeDataConsumerDAQModule` DAQ modules; as these modules are in appfwk's test area and consequently not installed, you'll need to put the appfwk repo in your source area rather than relying on it in its installed form. 

In two separate terminals, log in to the same node twice, and set yourself up for compiling and running as described in the instructions. The variable which will define the socket over which the two processes will communicate is called `connection_string` so, e.g., 
```
grep connection_string sourcecode/ipm/schema/ipm-zmqsender-job.json
```
yields
```
"connection_string": "tcp://127.0.0.1:29870"
```
and similarly for `ipm-zmqreceiver-job.json`. This means that the socket will be on the localhost at port 29870. Of course, make sure that port isn't being used, i.e., that
```
netstat -tlpn | grep 29870
```
doesn't list that port as already being listened on. If it _is_ in use, then you'll want to use a different port, and of course mentally substitute that port for the 29870 used here. 

Then, in terminal one, we'll launch a process which will send out vectors via TCP:
```
daq_application -c stdin://sourcecode/ipm/schema/ipm-zmqsender-job.json
```
and take the job up through the "conf" transition. Since the receiving process isn't receiving (and in fact doesn't exist) if you try to go through the "start" transition an error will occur. In the second terminal, if you type `netstat -tlpn | grep 29870` you'll see that the port is now in use, something along the lines of:
```
tcp        0      0 127.0.0.1:29870         0.0.0.0:*               LISTEN      38624/daq_applicati
```
Now let's launch the receiving process in the second terminal:
```
daq_application -c stdin://sourcecode/ipm/schema/ipm-zmqreceiver-job.json
```
and take it through the "start" transition. You should see something like:
```
2020-Dec-30 15:00:12,241 INFO [dunedaq::appfwk::FakeDataConsumerDAQModule::do_work(...) at /home/jcfree/daqbuild_v2.0.0_instructions/sourcecode/appfwk/test/plugins/FakeDataConsumerDAQModule.cpp:96] FDC: do_work
```
Then go back to the first terminal, and issue the "start" transition to the sending process. Data should begin flowing. In particular, the sending process should look like:
```
2020-Dec-30 15:01:24,907 DEBUG_0 [dunedaq::appfwk::FakeDataProducerDAQModule::do_work(...) at /home/jcfree/daqbuild_v2.0.0_instructions/sourcecode/appfwk/test/plugins/FakeDataProducerDAQModule.cpp:118] Produced vector 2 with contents {-3, -2, -1, 0, 1, 2, 3, 4, 5, 6} and size 10 DAQModule: fdp
2020-Dec-30 15:01:24,907 INFO [dunedaq::appfwk::FakeDataProducerDAQModule::do_work(...) at /home/jcfree/daqbuild_v2.0.0_instructions/sourcecode/appfwk/test/plugins/FakeDataProducerDAQModule.cpp:122] FDP "fdp" push 2
12-30 15:01:25.907032 ZmqSender     INFO send_(...): Starting send of 40 bytes
12-30 15:01:25.907060 ZmqSender     INFO send_(...): Completed send of 40 bytes
2020-Dec-30 15:01:25,907 INFO [dunedaq::ipm::VectorIntIPMSenderDAQModule::do_work(...) at /home/jcfree/daqbuild_v2.0.0_instructions/sourcecode/ipm/test/plugins/VectorIntIPMSenderDAQModule.cpp:107] : Sent 3 vectors DAQModule: viis
```
and the receiving process should look like:
```
2020-Dec-30 15:01:31,909 INFO [dunedaq::ipm::VectorIntIPMReceiverDAQModule::do_work(...) at /home/jcfree/daqbuild_v2.0.0_instructions/sourcecode/ipm/test/plugins/VectorIntIPMReceiverDAQModule.cpp:106] : Received vector 8 with size 10 DAQModule: viir
2020-Dec-30 15:01:32,252 INFO [dunedaq::appfwk::FakeDataConsumerDAQModule::do_work(...) at /home/jcfree/daqbuild_v2.0.0_instructions/sourcecode/appfwk/test/plugins/FakeDataConsumerDAQModule.cpp:108] FDC "fdc" pop 8
2020-Dec-30 15:01:32,252 DEBUG_0 [dunedaq::appfwk::FakeDataConsumerDAQModule::do_work(...) at /home/jcfree/daqbuild_v2.0.0_instructions/sourcecode/appfwk/test/plugins/FakeDataConsumerDAQModule.cpp:122] Received vector 8: {0, 1, 2, 3, 4, 5, 6, 7, 8, 9} DAQModule: fdc
```
Once you're satisfied with the result, you can terminate `daq_application` as you normally would. 
