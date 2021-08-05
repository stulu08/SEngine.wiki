# Creating an Triangle
## Creating the triangle
- Make sure to set up an [Layer](https://github.com/stulu08/SEngine/wiki/Layers) and override the `onAttach()` and `onUpdate(Stulu::Timestep timestep)` functions and push the layer using `Stulu::Application::pushLayer(Stulu::Layer)`
```
class ExampleLayer : public Stulu::Layer {
public:
	ExampleLayer()
		:Layer("Name") {};
	void onAttach() override {

	}
	void onUpdate(Stulu::Timestep timestep) override {

	}
};
```
- To store the vertices create an `Stulu::VertexArray` as a member of the class the other part should be done in the onAttach function<br>
`Stulu::Ref<Stulu::VertexArray> m_triangleVertexArray;`
- To create the triangle you need to define the vertices and the indices
```
uint32_t indices[3]{
	0,1,2,
};
float vertices[3 * 3] = {
	-0.5f, -0.5f, .0f,
	 0.5f, -0.5f, .0f,
	  .0f,  0.5f, .0f
};
```
- And now to tell the `Stulu::VertexArray` what the vertices and indices are create and define a `Stulu::VertexBuffer` and `Stulu::IndexBuffer` and define the VertexArray
```
m_triangleVertexArray = Stulu::VertexArray::create();
Stulu::Ref<Stulu::VertexBuffer> vertexBuffer = Stulu::VertexBuffer::create(sizeof(vertices), vertices);
Stulu::Ref<Stulu::IndexBuffer> indexBuffer = Stulu::IndexBuffer::create(sizeof(indices) / sizeof(uint32_t), indices);
```
- To tell the VertexBuffer for what the indices are create a `Stulu::BufferLayout` with a `Stulu::ShaderDataType::Float3` and a name and setLayout using `Stulu::VertexBuffer::setLayout(const Stulu::BufferLayout& layout)`
```
Stulu::BufferLayout layout = {
	{ Stulu::ShaderDataType::Float3, "a_pos" },
};
vertexBuffer->setLayout(layout);
```
- Now add the VertexBuffer to the VertexArray and set the IndexBuffer
```
m_triangleVertexArray->addVertexBuffer(vertexBuffer);
m_triangleVertexArray->setIndexBuffer(indexBuffer);
```
- Your onAttaxh function should look like this now
```
void onAttach() override {
	uint32_t indices[3]{
		0,1,2,
	};
	float vertices[3 * 3] = {
		-0.5f, -0.5f, .0f,
		 0.5f, -0.5f, .0f,
		  .0f,  0.5f, .0f
	};

	m_triangleVertexArray = Stulu::VertexArray::create();
	Stulu::Ref<Stulu::VertexBuffer> vertexBuffer = Stulu::VertexBuffer::create(sizeof(vertices), vertices);
	Stulu::Ref<Stulu::IndexBuffer> indexBuffer = Stulu::IndexBuffer::create(sizeof(indices) / sizeof(uint32_t), indices);

	Stulu::BufferLayout layout = {
		{ Stulu::ShaderDataType::Float3, "a_pos" },
	};
	vertexBuffer->setLayout(layout);

	m_triangleVertexArray->addVertexBuffer(vertexBuffer);
	m_triangleVertexArray->setIndexBuffer(indexBuffer);
}
```
## Drawing the triangle
- Now to actually draw the triangle go to the onUpdate function and set the clear color using `Stulu::RenderCommand::setClearColor(const glm::vec4&)` and clear the window with `Stulu::RenderCommand::clear()`
```
Stulu::RenderCommand::setClearColor({0.0f, 0.0f, 0.0f, 0.0f}); //sets the clear color to black
Stulu::RenderCommand::clear();
```
- Now bind the VertexArray and draw it
```
m_triangleVertexArray->bind();
Stulu::RenderCommand::drawIndex(m_triangleVertexArray);
```
- Your layer code should know look like this and you should get a black window with a white triangle
```
class ExampleLayer : public Stulu::Layer {
public:
	ExampleLayer()
		:Layer("Name") {};
	void onAttach() override {
		uint32_t indices[3]{
			0,1,2,
		};
		float vertices[3 * 3] = {
			-0.5f, -0.5f, .0f,
			 0.5f, -0.5f, .0f,
			  .0f,  0.5f, .0f
		};
		m_triangleVertexArray = Stulu::VertexArray::create();
		Stulu::Ref<Stulu::VertexBuffer> vertexBuffer = Stulu::VertexBuffer::create(sizeof(vertices), vertices);
		Stulu::Ref<Stulu::IndexBuffer> indexBuffer = Stulu::IndexBuffer::create(sizeof(indices) / sizeof(uint32_t), indices);

		Stulu::BufferLayout layout = {
			{ Stulu::ShaderDataType::Float3, "a_pos" },
		};
		vertexBuffer->setLayout(layout);

		m_triangleVertexArray->addVertexBuffer(vertexBuffer);
		m_triangleVertexArray->setIndexBuffer(indexBuffer);
	}
	void onUpdate(Stulu::Timestep timestep) override {
		//render
		Stulu::RenderCommand::setClearColor({0.0f, 0.0f, 0.0f, 0.0f});
		Stulu::RenderCommand::clear();

		m_triangleVertexArray->bind();
		Stulu::RenderCommand::drawIndex(m_triangleVertexArray);
	}
private:
	Stulu::Ref<Stulu::VertexArray> m_triangleVertexArray;
};
```
![](https://github.com/stulu08/SEngine/raw/main/resources/wiki/Creating%20an%20Triangle/white%20triangle.png)