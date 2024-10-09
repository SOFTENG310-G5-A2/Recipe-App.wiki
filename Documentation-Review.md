_This page highlights key challenges faced upon joining the project._

# Unable To Run Server Due to Busy Port
Coming from milestone 1, the server would always and only run on port 5000. While this was not an issue for many of us, some team members had their port 5000 busy, thus the server would refuse to start.

To overcome this we added changes to the current logic that instead of only trying to run the server on port 5000, it would then keep on looking and trying on the next available ports if the current port it attempts to use is already in use.