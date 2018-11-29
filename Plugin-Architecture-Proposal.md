# Amplify plugin architecture Proposal
Amplify CLI is built such that it can be extended using plugins. All the categories and providers are plugins. It uses [gluegun](https://github.com/infinitered/gluegun) to support plugins. Gluegun plugin system allows users to easily add command using plugins. It exposes an context/toolbox object for each plugin command.  
