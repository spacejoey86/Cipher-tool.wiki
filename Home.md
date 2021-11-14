# Getting started
Recommended method: 
1. Download Git [ here](https://git-scm.com/) and install
2. Open the git bash tool in the folder you want to put the cipher tool
3. use the command `git clone https://github.com/spacejoey86/Cipher-tool.git`
4. After you do this the first time use the command `git pull` instead

Method without git:
1. Go to the main page of this github repository, press the green 'code' button and then 'Download ZIP'
2. Unzip the ZIP file

# The interface
## Menu bar
(add screenshot)

Under the _file menu_ there are tools for inputting and outputting text, and resetting the program

The _analysis menu_ adds _stages_ for analysing cipher text, for example _frequency analysis_

The _text stage menu_ is for adding _stages _ that manipulate the text, such as removing punctuation

The _solve stage menu_ adds _stages_ which decode/encode ciphertext

Finally, the _output menu_ adds stages that modify the output after all the other stages are done.

## Stages list

This is a list of all the stages you have added. The first one is always 'input' - you cannot remove it or add another.

To select a stage, click on it. Any options will appear on the left hand side of the program in the _stages frame_
At the bottom of the stages list are three buttons. They move the selected stage up, delete it or move it down.

To the left of each stage is a check box. You can untick it to disable that stage. It will not process the ciphertext.

Tip: You can use the shortcuts `Control + page up`/`page down` and `Control + tab`/`Control + shift + tab` to switch between the stages quickly

## Stages frame

(add image)

This shows the options for each stage, or results of analysis. See the wiki page for each stage for details

## Output

On the right you will see the output, after your ciphertext has been passed through all the enabled stages.

