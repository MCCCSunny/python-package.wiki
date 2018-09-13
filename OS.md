## log等级说明
`import os`<br/>
`os.environ[‘TF_CPP_MIN_LOG_LEVEL‘]=‘1‘ # 这是默认的显示等级，显示所有信息`<br/>

`import os`<br/>
`os.environ[‘TF_CPP_MIN_LOG_LEVEL‘]=‘2‘ # 只显示 warning 和 Error`<br/>

`import os`<br/>
`os.environ[‘TF_CPP_MIN_LOG_LEVEL‘]=‘3‘ # 只显示 Error`<br/>