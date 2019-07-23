#!/bin/bash<br>

echo hello<br>
if [ $? -ne 0 ]; then<br>
&nbsp;&nbsp;echo world<br>
fi<br>