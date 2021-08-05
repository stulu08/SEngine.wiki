# Creating an Application

- At first check if you included `#include <Stulu.h>`
- Then you should create a class which implements `Stulu::Application`
```
class TestApp : public Stulu::Application {
public:
	TestApp() {
		
	}
	~TestApp() {

	}
};
```
- And now to tell the Engine what your application is, define the `Stulu::CreateApplication` functionin a .cpp file and return your Application as an pointer  and dont forget to `#include <Stulu/Core/EntryPoint.h>` 
```
#include <Stulu/Core/EntryPoint.h>

Stulu::Application* Stulu::CreateApplication() {
	return new TestApp();
}
```