# Layers
### Creating an Layer
#### - Create a class which derives from Stulu::Layer 
`class ExampleLayer : public Stulu::Layer`
#### - The constructor should initilize the Stulu::Layer with a name 
`ExampleLayer () :Layer("Name"){}`
#### - Now you can start using the Layer and override some functions
```
void onAttach() override; //called when the layer is pushed into the layerstack
void onDetach() override; //called when the layer is removed from the layerstack
void onEvent(Stulu::Event& e) override; // called when an Stulu::Event is called
void onUpdate(Stulu::Timestep timestep) override;  //called when the application is updated
void onImguiRender(Stulu::Timestep timestep) override; //called after ImGui::begin() in the application update looop
```
#### - You push the layer as an overlay or as an layer in your Application class
`Application::pushLayer(new ExampleLayer); // adds the layer to the layerstack` <br>
`Application::pushOverlay(new ExampleLayer); // adds the layer at end of the layerstack`
#### Notice
##### - You dont need to override all virtual functions
##### - You need push the layer as a pointer