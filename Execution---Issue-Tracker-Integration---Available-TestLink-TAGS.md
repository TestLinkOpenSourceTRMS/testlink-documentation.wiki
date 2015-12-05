When creating an Issue using the available API, you can provide some TestLink data in the issue description
simply using one of the following TAGS, that will be replaced before sending info to issue tracking system

%%TESTER%%&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;User (login name) that is creating the issue

%%BUILD%%&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Build Name

%%TESTPLAN%%&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Test Plan Name

%%EXECTS%%&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Execution Timestamp in ISO FORMAT

%%EXECSTATUS%%&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Execution Status

%%EXECNOTES%%&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Execution Notes

%%EXECID%%&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Execution ID (internal TestLink ID)

%%EXECATTn%      Execution Attachment n is the attachment ID. (Refer to http://mantis.testlink.org/view.php?id=6982 for details)
