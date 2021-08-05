# Creating an Application

#### 1. At first check if you included `#include <Stulu.h>`
#### 2. Then you should create a class which implements `Stulu::Application`
```
class TestApp : public Stulu::Application {
public:
	TestApp() {
		
	}
	~TestApp() {

	}
};
```
#### 3. And now to create the Engine you define the `Stulu::CreateApplication` function in a .cpp file and return your Application as an pointer
```
Stulu::Application* Stulu::CreateApplication() {
	return new TestApp();
}
```