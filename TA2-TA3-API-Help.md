* TA2/TA3 API

    * [https://datadrivendiscovery.org/wiki/pages/viewpage.action?pageId=4260430](https://datadrivendiscovery.org/wiki/pages/viewpage.action?pageId=4260430)

        * [https://gitlab.com/datadrivendiscovery/ta3ta2-api](https://gitlab.com/datadrivendiscovery/ta3ta2-api) 

            * core.proto is the core API

    * gRPC

        * [https://developers.google.com/protocol-buffers/docs/proto](https://developers.google.com/protocol-buffers/docs/proto)

        * Proto3 is being used

        * Python specific page: [https://developers.google.com/protocol-buffers/docs/pythontutorial](https://developers.google.com/protocol-buffers/docs/pythontutorial) 

            * [https://grpc.io/docs/tutorials/basic/python.html](https://grpc.io/docs/tutorials/basic/python.html) - getting started in Python

            * How to use generated code: [https://developers.google.com/protocol-buffers/docs/reference/python-generated](https://developers.google.com/protocol-buffers/docs/reference/python-generated) 

        * Info on the proto file that defines the messages that will be used to communicate between systems

        * Make sure to compile .proto files first

        * Should probably wrap generated messages in Python classes

        * Example code for using proto files  [https://github.com/google/protobuf/tree/master/examples](https://github.com/google/protobuf/tree/master/examples) 

    * Problem Schema: [https://gitlab.datadrivendiscovery.org/MIT-LL/d3m_data_supply/blob/shared/documentation/problemSchema.md](https://gitlab.datadrivendiscovery.org/MIT-LL/d3m_data_supply/blob/shared/documentation/problemSchema.md) 

    * Sessions

        * TA2s need to support at least one session. It can return an error with a human readable description if someone tries to create a session when one is already running

    * Pipeline

    * Dataset

* Submission guide for TA2 [https://datadrivendiscovery.org/wiki/display/gov/Submission+Guide+for+TA2](https://datadrivendiscovery.org/wiki/display/gov/Submission+Guide+for+TA2)

    * Quicker overview: [https://datadrivendiscovery.org/wiki/display/gov/%28Jan_2018%29+TA2+Submission+Instructions](https://datadrivendiscovery.org/wiki/display/gov/%28Jan_2018%29+TA2+Submission+Instructions) 

    * Submission instructions [https://datadrivendiscovery.org/wiki/display/gov/%28Jan_2018%29+TA2+Submission+Instructions](https://datadrivendiscovery.org/wiki/display/gov/%28Jan_2018%29+TA2+Submission+Instructions)

        * Make sure docker images use stable tag

        * Files associated with submission

            * [https://datadrivendiscovery.org/wiki/display/gov/Files+Associated+with+a+Submission](https://datadrivendiscovery.org/wiki/display/gov/Files+Associated+with+a+Submission) 

        * ta2_search command has to be able to be run as entrypoint of container

    * Single container submission would probably be easier

* Evaluation Environment ([https://datadrivendiscovery.org/wiki/display/gov/Evaluation+Environment](https://datadrivendiscovery.org/wiki/display/gov/Evaluation+Environment))

    * Single container submission

    * Be able to build a simple pipeline

// Run this command to compile core.proto (into core_pb2.py)  in current directory  
`$ protoc --python_out=. core.proto`

-- Example building a PipelineExportRequest message

~~~~import core_pb2

sessionContext = core_pb2.SessionContext()

sessionContext.session_id = '1'

print(sessionContext)

pipelineExportRequest = core_pb2.PipelineExportRequest()

# You can either use CopyFrom or set the field directly (in this case it is for the context field) 

pipelineExportRequest.context.CopyFrom(sessionContext)

pipelineExportRequest.context.session_id = sessionContext.session_id

pipelineExportRequest.pipeline_id = '1'

pipelineExportRequest.pipeline_exec_uri = '/test'

print(pipelineExportRequest)
~~~~

