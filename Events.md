# Events
## - Using Events 
- In the `onEvent(Stulu::Event& e)` function in any layer you can dispatch Events
- Create a `Stulu::EventDispatcher(Stulu::Event)`
- Now dispatch the Event with `EventDispatcher::dispatch<Stulu::EventType>(ST_BIND_EVENT_FN(EventFunction))`
- The Event function should return a bool and take the Event as paramenter `bool onWindowClose(WindowCloseEvent& e)`
```
void ExampleLayer::onEvent(Stulu::Event& e) {
	EventDispatcher dispacther(e);
	dispacther.dispatch<WindowCloseEvent>(ST_BIND_EVENT_FN(ExampleLayer::onWindowClose));
}
bool ExampleLayer::onWindowClose(WindowCloseEvent& e) {
	return false;
}
```
## - All suported Events
* ### MouseScrollEvent -> Stulu::EventType::MouseScroll
`float getXOff() const //returns the x axis of the mouse wheel` <br>
`float getYOff() const //returns the x axis of the mouse wheel`
* ### MouseMoveEvent -> Stulu::EventType::MouseMove
`float getX() const //returns the x position of the mouse` <br>
`float getY() const //returns the y position of the mouse`
* ### MouseButtonDownEvent -> Stulu::EventType::MouseButtonDown
`int getButton() const // returns the keycode of the pressed mousebutton`
* ### MouseButtonUpEvent -> Stulu::EventType::MouseButtonUp
`int getButton() const // returns the keycode of the released mousebutton`

* ### KeyTypedEvent -> Stulu::EventType::KeyTyped
`int getKeyCode() const // returns the keycode of the pressed key`

* ### WindowResizeEvent -> Stulu::EventType::WindowResize
`unsigned int getWidth() //returns the width of the window` <br>
`unsigned int getHeight() //returns the height of the window`
* ### WindowCloseEvent -> Stulu::EventType::WindowClose

