## Introduction

We assume your Todo server is running at 127.0.0.1:8080 and the corresponding MCP server is running at 127.0.0.1:8081 .
We also assume you have Visual Studio Code with Copilot.

In this page we will describe how to connect the MCP server to the Copilot agent, giving it the ability to add todo items.

## Configuring Copilot


### Agent mode
Open Visual Studio Code Copilot and put it in `Agent` mode.

<img width="1506" height="330" alt="image" src="https://github.com/user-attachments/assets/9785e600-9b41-4173-9e50-e44e88fb2a78" />

### Adding MCP tools

Enter the `Configure Tools` menu 
<img width="1506" height="238" alt="image" src="https://github.com/user-attachments/assets/ea186fa6-4c45-42ec-aadf-b642cb50b31a" />

In the `Configure Tools` menu, enter `Add MCP Server...`
<img width="1388" height="530" alt="image" src="https://github.com/user-attachments/assets/95c24771-cc9a-479f-a1a8-75e828a8d40a" />

Select `HTTP Server`
<img width="1391" height="523" alt="image" src="https://github.com/user-attachments/assets/3685ce23-32a2-4a2b-aab8-caf386542d8d" />

Configure the url for the Todo MCP server `http://127.0.0.1:8081/sse`
<img width="1390" height="523" alt="image" src="https://github.com/user-attachments/assets/b019b85a-aa1d-4d01-91be-f5a0b48bf923" />

Press `enter` and add a title `my todo server`
<img width="1391" height="522" alt="image" src="https://github.com/user-attachments/assets/20dc4d6c-2ed9-432e-890d-f17c1a529770" />

Press `enter` and the MCP configuration file will be opened with the new server added:
<img width="1392" height="521" alt="image" src="https://github.com/user-attachments/assets/1e99851a-d203-45d8-a9b6-d1b07be25113" />

## Listing the Tools

To check that the tools are actually added, open the tools window once again and it should show in the listing:
(Note: you might have to scroll down)
<img width="1392" height="522" alt="image" src="https://github.com/user-attachments/assets/db46540f-dd5d-480c-bad6-915d1605a42c" />


## Using the tools

Now let's use the tools. A chat example:
<img width="632" height="746" alt="image" src="https://github.com/user-attachments/assets/2cbb9a0b-419e-415e-8157-c73c0eeb3755" />

You can double check that the Todo server has been called by calling the REST server directly using the `.http` test script in the `test` directory of the project (`todo-server/src/test/call todo server.http`). 
In my case it returned the following:
<img width="920" height="533" alt="image" src="https://github.com/user-attachments/assets/087b0f1c-0789-4b65-aad8-bd868b62ff99" />


## Troubleshooting

If the connection with the MCP server fails, a warning signal shows:

<img width="632" height="179" alt="image" src="https://github.com/user-attachments/assets/e355448b-7fb8-472c-a195-8cc88557f552" />


### Console
Clicking on the signal icon opens the output console

<img width="1341" height="342" alt="image" src="https://github.com/user-attachments/assets/11eba50a-5939-4635-a82a-37fd53dff191" />

Read the output to see what is wrong

### Editing MCP json

When editing the `mcp.json` to edit the mcp server connection.
After modifying, use the controls to restart the client (or server if it is a stdio connection)
<img width="681" height="377" alt="image" src="https://github.com/user-attachments/assets/94c4c384-a5b8-4877-84aa-1882fda634eb" />

