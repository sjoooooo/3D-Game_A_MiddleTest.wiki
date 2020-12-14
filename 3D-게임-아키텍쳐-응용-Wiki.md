#  🎮 3D 게임 아키텍쳐 응용 총 정리 Wiki Page

## 📋 목차
### - 7주차 Wiki 정리
### - 중간과제 Wiki 정리
### - 8주차 Wiki 정리
### - 9주차 Wiki 정리
### - 기말과제 Wiki 정리

---

## 📗 7주차 Wiki 정리
### 7주차 진행 과정

- RenderableObject , NonRenderableObject 추가 및 코드 수정

- Sphere 및 코드 수정

- 오류가 발생하여 파일 변경 및 추가 코드 수정

- 업데이트 인터페이스 추가, 공통함수 처리 방법 개선, 렌더러 코드 수정, 코드 개선 및 정리

### 7주차 주요 코드

- main.cpp
#### sphere와 cube를 renderer 에서 바로 렌더링 처리하게끔 설정됨
```c++
int main()
{
	FileManager* filemgr = FileManager::instance();

	Renderer* renderer = Renderer::instance();
	renderer->init();

	Sphere* sphere = new Sphere(filemgr);
	renderer->addObject(sphere);
	sphere->SetPosition(-1.0f, 0.0f, 0.0f);

	RenderableObject* cube = new RenderableObject();
	renderer->addObject(cube);
	cube->SetPosition(1.0f, 0.0f, 0.0f);

	filemgr->loadOBJs(
		cube,
		"cube.obj",
		"goldskin.BMP",
		"20161614_vs.shader",
		"20161614_fs.shader"
	);


	NonRenderableObject* non_render_obj = new NonRenderableObject();

	while (true)
	{
		renderer->renderglClear();

		renderer->renderObj();
		renderer->Update(non_render_obj);

		renderer->renderSwap();

	}

	renderer->shutDown();

	delete cube;
	delete sphere;
	delete renderer;

	return 0;
}
```
- IUpdater.h
#### Update 부분을 인터페이스화 시켜서 필요한 부분에서 간단히 사용하게끔 설정
```c++
class IUpdater
{
public:
	virtual void Update(IUpdater* Iupdater) = 0;
};
```
- Renderer.h
#### Renderer 개선 및 List 사용을 통한 Obj 렌더링 최적화
```c++
class Renderer : public ICleanUp, public IUpdater
{
private:
	GLFWwindow* window;

	// Obj를 한번에 렌더하기 위한 리스트
	std::vector<RenderableObject*> Obj_List;

public:
	GLFWwindow* GetWindow() const { return window; }

public:
	static Renderer* instance()
	{
		static Renderer instance;

		return &instance;
	}
public:
	glm::mat4 getPosition(glm::mat4 Model, RenderableObject* src_obj);

public:
	void render(RenderableObject* src_obj);
	void renderObj();
	void addObject(RenderableObject* render_obj);
	void init();

	void renderglClear();
	void renderSwap();
	void Obj_Shutdown(RenderableObject* src_obj);

	virtual void Update(IUpdater *Iupdater) override;
	virtual void shutDown() override;
};
```
### 7주차 출력화면

![7주차 출력](https://user-images.githubusercontent.com/63704814/102006841-73e14100-3d67-11eb-90eb-1cd274d346eb.PNG)

---

## 📓 중간과제 Wiki 정리
### 중간과제 진행 과정

- 키보드를 입력받아서 (W,A,S,D) 1인칭 시점의 카메라 이동 구현 및 (ESC)로 창 종료

- 각종 obj들의 구별 그리고 설치

- 코드의 수정 및 정리

- 배경 설정 및 게임 화면과 같은 오브젝트 추가

### 중간과제 주요 코드

- main.cpp
#### 필요한 오브젝트들을 간단한 위치정보와 이름만으로 구성하게끔 설정
```c++
int main()
{
	FileManager* filemgr = FileManager::instance();

	Renderer* renderer = Renderer::instance();
	renderer->init();

	Sphere* contatiner = new Sphere(filemgr);
	renderer->addObject(contatiner1);
	contatiner->SetPosition(-10.0f, 0.0f, 0.0f);

	LoadBackground* background = new LoadBackground(filemgr);
	renderer->addObject(background);
	background->SetPosition(0.0f, 0.0f, 0.0f);

	House* house = new House(filemgr);
	renderer->addObject(house);
	house->SetPosition(30.0f, 0.5f, 10.0f);

	RenderableObject* woodtower = new RenderableObject();
	renderer->addObject(woodtower);
	woodtower->SetPosition(10.0f, -0.5f, -10.0f);

	RenderableObject* ground = new RenderableObject();
	renderer->addObject(ground);
	ground->SetPosition(0.0f, 0.0f, 0.0f);


	filemgr->loadOBJs(
		ground,
		"ground.obj",
		"snow.BMP",
		"20161614_vs.shader",
		"20161614_fs.shader"
	);

	filemgr->loadOBJs(
		woodtower,
		"woodtower.obj",
		"silverskin.BMP",
		"20161614_vs.shader",
		"20161614_fs.shader"
	);


	NonRenderableObject* non_render_obj = new NonRenderableObject();

	while (true)
	{
		renderer->renderglClear();

		renderer->renderObj();
		renderer->Update(non_render_obj);

		renderer->renderSwap();

		renderer->renderEnd();
	}

	renderer->shutDown();
	

	delete background;
	delete ground;
	delete contatiner;
	delete renderer;

	return 0;
}
```

- LoadBackground.cpp
#### 거꾸로된 반구를 이용한 하늘 생성
```c++
LoadBackground::LoadBackground(FileManager* filepath)
{
	TextureID = glGetUniformLocation(programID, "myTextureSampler");

	filepath->loadOBJ("halfsphere.obj", vertices, uvs, normals);

	programID = filepath->LoadShaders("20161614_vs.shader", "20161614_fs.shader");

	Texture = filepath->loadBMP("skyblue.BMP");

	MatrixID = glGetUniformLocation(programID, "MVP");
	ViewMatrixID = glGetUniformLocation(programID, "V");
	ModelMatrixID = glGetUniformLocation(programID, "M");

	glGenBuffers(1, &vertexbuffer);
	glBindBuffer(GL_ARRAY_BUFFER, vertexbuffer);
	glBufferData(GL_ARRAY_BUFFER, vertices.size() * sizeof(glm::vec3), &vertices[0], GL_STATIC_DRAW);

	glGenBuffers(1, &uvbuffer);
	glBindBuffer(GL_ARRAY_BUFFER, uvbuffer);
	glBufferData(GL_ARRAY_BUFFER, uvs.size() * sizeof(glm::vec2), &uvs[0], GL_STATIC_DRAW);

	glGenBuffers(1, &normalbuffer);
	glBindBuffer(GL_ARRAY_BUFFER, normalbuffer);
	glBufferData(GL_ARRAY_BUFFER, normals.size() * sizeof(glm::vec3), &normals[0], GL_STATIC_DRAW);

	glUseProgram(programID);
	LightID = glGetUniformLocation(programID, "LightPosition_worldspace");

}

```
- renderer.cpp
#### 키보드 입력 및 카메라의 위치 이동설정
```c++
// 앞으로 이동
	if (glfwGetKey(GetWindow(), GLFW_KEY_W) == GLFW_PRESS) {
		position += direction * deltaTime * MoveSpeed;
	}
	// 뒤로 이동
	if (glfwGetKey(GetWindow(), GLFW_KEY_S) == GLFW_PRESS) {
		position -= direction * deltaTime * MoveSpeed;
	}
	// 오른쪽으로 이동
	if (glfwGetKey(GetWindow(), GLFW_KEY_D) == GLFW_PRESS) {
		position += right * deltaTime * MoveSpeed;
	}
	// 왼쪽으로 이동
	if (glfwGetKey(GetWindow(), GLFW_KEY_A) == GLFW_PRESS) {
		position -= right * deltaTime * MoveSpeed;
	}
```


### 중간과제 출력 화면 및 설명

- 구현 영상은 클래스룸에 제출 하였습니다.

- 서든어택의 웨어하우스 맵에서 영감을 얻었습니다.

- 하늘을 땅의 경계를 어떻게 구현시킬지 고민하다 구를 반으로 갈라 뒤집어서 돔 형식으로 배치하여 하늘과 땅을 나누었습니다.

- 구현된 화면의 사진

![중간과제 출력](https://user-images.githubusercontent.com/63704814/102007204-4649c700-3d6a-11eb-91ac-20afb213b9ce.PNG)

- 서든어택의 웨어하우스 사진

![2](https://user-images.githubusercontent.com/63704814/97273120-44897a00-1876-11eb-8167-0fdc7803ed1f.PNG)


---

## 📘 8주차 Wiki 정리
### 8주차 진행 과정

- FPS 관련 기능 추가

- 렌더링은 가변프레임으로, 업데이트는 고정프레임으로 설정 변경

- 8주차의 tag 내용은 중간고사 tag에 포함됨

### 8주차 주요 코드

- main.cpp
#### 프레임 측정 기능을 추가해주기 위한 main문의 부분 수정
```c++
while (true)
	{
		renderer->renderglClear();

		// 고정프레임 사용, 제거시 가변프레임이 됨
		if (TimeManager::GetInstance()->IsRenderTiming())
		{
			renderer->Update(non_render_obj);
		}

		renderer->renderObj();

		renderer->renderSwap();

		renderer->renderEnd();
	}
```

- TimeManager.cpp
#### 초당 프레임 동작을 확인하여 출력하기 위한 코드
```c++
TimeManager* TimeManager::instance = 0;

TimeManager::TimeManager()
{
	// 프레임 측정 관련 셋업
	_targetframe = 60;
	
	QueryPerformanceFrequency(&_frameInfo);
	QueryPerformanceCounter(&_prevFrameCounter);

	// fps 60 고정
	_perFrame = _frameInfo.QuadPart / (double)_targetframe;
	std::cout << _targetframe << std::endl;
}

bool TimeManager::IsRenderTiming()
{
	QueryPerformanceCounter(&_nowFrameCounter);

	double time_distance = _nowFrameCounter.QuadPart - (double)_prevFrameCounter.QuadPart;

	// 렌더링 타이밍
	if (time_distance > _perFrame)
	{
		_prevFrameCounter = _nowFrameCounter;

		// 1초 간격 동작 확인
		count = 0;

		if (count++ > _targetframe)
		{
			std::cout << "1초" << std::endl;

			count = 0;
		}

		std::cout << "dis:" << time_distance << " Fps:" << _frameInfo.QuadPart / time_distance << std::endl;

		return true;
	}
	
	return false;
}
```


### 8주차 출력화면
![20161614_강성주_8주차_진행과정](https://user-images.githubusercontent.com/63704814/97977018-deb96700-1e0e-11eb-8db9-855c4b30c93a.gif)

---

## 📙 9주차 Wiki 정리
### 9주차 진행 과정

- 오브젝트 구조에 template 적용 완료

- Nonrender, render 모두 적용 완료

- 전체적인 코드 수정 및 코드 최적화

- 불필요한 코드 제거 및 이동

### 9주차 주요 코드

- main.cpp
#### 템플릿을 적용하였으며, 불필요한 부분을 전부 제거하여 깔끔하게 정리하였습니다
```c++
int main()
{
	FileManager* filemgr = FileManager::instance();
	Renderer* renderer = Renderer::instance();
	Object* sphere = new Object();
	NonRenderableObject* non_render_obj = new NonRenderableObject();

	renderer->init();

	while (true)
	{
		renderer->renderglClear();

		// 고정프레임 사용, 제거시 가변프레임이 됨
		if (TimeManager::GetInstance()->IsRenderTiming())
		{
			renderer->Update();
		}

		renderer->render();

		renderer->renderSwap();

		renderer->renderEnd();
	}

	renderer->shutDown();
	

	delete sphere;
	delete non_render_obj;

	return 0;
}
```
- renderer.cpp
#### iterator를 사용하여 구조를 단순화시킴
```c++
void Renderer::addObject(RenderableObject* render_obj)
{
	Obj_List.push_back(render_obj);
}

void Renderer::addNonRenderObject(NonRenderableObject* render_obj)
{
	nonObj_List.push_back(render_obj);
}

void Renderer::init()
{
	// Initialise GLFW
	if (!glfwInit())
	{
		fprintf(stderr, "Failed to initialize GLFW\n");
		getchar();
		return;
	}

	glfwWindowHint(GLFW_SAMPLES, 4);
	glfwWindowHint(GLFW_CONTEXT_VERSION_MAJOR, 3);
	glfwWindowHint(GLFW_CONTEXT_VERSION_MINOR, 3);
	glfwWindowHint(GLFW_OPENGL_FORWARD_COMPAT, GL_TRUE); // To make MacOS happy; should not be needed
	glfwWindowHint(GLFW_OPENGL_PROFILE, GLFW_OPENGL_CORE_PROFILE);

	// Open a window and create its OpenGL context
	window = glfwCreateWindow(1024, 768, " 20161614 ", NULL, NULL);
	if (window == NULL) {
		fprintf(stderr, "Failed to open GLFW window. If you have an Intel GPU, they are not 3.3 compatible. Try the 2.1 version of the tutorials.\n");
		getchar();
		glfwTerminate();
		return;
	}
	glfwMakeContextCurrent(window);

	// Initialize GLEW
	glewExperimental = true; // Needed for core profile
	if (glewInit() != GLEW_OK) {
		fprintf(stderr, "Failed to initialize GLEW\n");
		getchar();
		glfwTerminate();
		return;
	}

	// Ensure we can capture the escape key being pressed below
	glfwSetInputMode(window, GLFW_STICKY_KEYS, GL_TRUE);

	// Set the mouse at the center of the screen
	glfwPollEvents();
	glfwSetCursorPos(window, 1024 / 2, 768 / 2);

	// Dark blue background
	glClearColor(0.2f, 0.2f, 0.2f, 0.0f);

	// Enable depth test
	glEnable(GL_DEPTH_TEST);
	// Accept fragment if it closer to the camera than the former one
	glDepthFunc(GL_LESS);

	// Cull triangles which normal is not towards the camera
	glEnable(GL_CULL_FACE);

	for (std::vector<RenderableObject*>::iterator iter = Obj_List.begin(); iter != Obj_List.end(); iter++)
	{
		(*iter)->init();
	}

	for (std::vector<NonRenderableObject*>::iterator iter = nonObj_List.begin(); iter != nonObj_List.end(); iter++)
	{
		(*iter)->init();
	}
}

void Renderer::render()
{
	for (std::vector<RenderableObject*>::iterator iter = Obj_List.begin(); iter != Obj_List.end(); iter++)
	{
		(*iter)->render();
	}

	for (std::vector<NonRenderableObject*>::iterator iter = nonObj_List.begin(); iter != nonObj_List.end(); iter++)
	{
		(*iter)->render();
	}
}

void Renderer::setPosition(float x, float y, float z)
{

}

void Renderer::Update()
{
	for (std::vector<RenderableObject*>::iterator iter = Obj_List.begin(); iter != Obj_List.end(); iter++)
	{
		(*iter)->Update();
	}

	for (std::vector<NonRenderableObject*>::iterator iter = nonObj_List.begin(); iter != nonObj_List.end(); iter++)
	{
		(*iter)->Update();
	}
}

void Renderer::shutDown()
{
	for (std::vector<RenderableObject*>::iterator iter = Obj_List.begin(); iter != Obj_List.end(); iter++)
	{
		(*iter)->shutDown();
	}

	for (std::vector<NonRenderableObject*>::iterator iter = nonObj_List.begin(); iter != nonObj_List.end(); iter++)
	{
		(*iter)->shutDown();
	}

	glfwTerminate();
}

void Renderer::renderglClear()
{
	glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT);
}

void Renderer::renderSwap()
{
	glfwSwapBuffers(window);
	glfwPollEvents();
}

void Renderer::renderEnd()
{
	if (glfwGetKey(window, GLFW_KEY_ESCAPE) == GLFW_PRESS)
	{
		exit(0);
	}
}
```
### 9주차 출력화면
![9주차 출력](https://user-images.githubusercontent.com/63704814/102007482-d1c45780-3d6c-11eb-8b56-4b976c4a35f8.PNG)

## 📔 기말과제 Wiki 정리
### 기말과제 진행 과정

- 진행중
