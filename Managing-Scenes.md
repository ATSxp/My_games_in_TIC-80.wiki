
### Hi! Today I'll be teaching you how to create a scene management system =). 
### This system is responsible for handling scenes such as the Menu, Options and even the Gameplay itself.

# Time to work!
I will open my TIC-80 and create a new file
```lua
-- name: Scene Manager
-- author: (you)
-- desc:   short description
-- script: lua

t = 0

function TIC()
	
	t = t + 1
end
```

Our objective here is to create a function capable of showing us the scene we want, in a motorized way.

So I'll start by creating a function called ```sceneManager``` it will have the same schema as the common entity management functions, see:
```lua
function sceneManager()
	local s = {}

	return s
end
```
This function will return a table, the reason will be explained later

Time to add some essential variables
```lua
function sceneManager()
	local s = {}
	s.scenes = {}
	s.current_scenes = ""
	s.overlayer = {}

	return s
end
```
Three variables of the table were created, ```s.scenes``` will be responsible for storing our scenes, ```s.current_scenes``` is responsible for telling us which index the table is in, that is, which current scene is being performed and last but not least ```s.overlayer``` this one is optional, a table that will draw and update over everyone in the scene.

Now we can with the declared variables we can proceed, now I will create some functions:
```lua
-- in sceneManager function
function s:add(scene, name)
	s.scenes[name] = scene
end

function s:active(name)
	s.current_scene = name
	s.scenes[s.current_scene]:onActive()
end

function s:pop()
	table.remove(s.overlayer, 1)
	if #s.overlayer > 1 then
		s.s.scenes[1]:onActive()
	end
end

function s:push(overlay)
	table.insert(s.overlayer, 1, overlay)
	overlay:onActive()
end

function s:update()
	s.scenes[s.current_scene]:update()
	for i, v in ipairs(s.overlayer)do
		v:update()
	end
end

function s:draw()
	s.scenes[s.current_scene]:draw()
	for i, v in ipairs(s.overlayer)do
		v:draw()
	end
end
```
I know, it's too much function! But don't be scared, I'll explain one by one, it's easy, I swear.

Let's start with the function ```s:add(scene, name)```, as the name says it will add the scenes, its parameters are simple ```scene``` is for us to put a function (function? In a parameter? What are you talking about? Calm down little grasshopper, I'll get there soon), ```name``` is for us to choose the name of the scene, very important because it will be with this name that we will be able to access it in the table ` ``scenes```.
```lua
function s:add(scene, name)
	s.scenes[name] = scene
end
```

It's the turn of the ```s:active(name)``` function, it "activates" the scene, its parameter tells us which scene it will activate (using the name we decided in the second parameter of the function ```s:add ```)

(this is optional)
as soon as this function is called it also calls a function, this function is not in ```sceneManager```, but later on you will understand.
```lua
function s:active(name)
	s.current_scene = name
	s.scenes[s.current_scene]:onActive()
end
```

The ```s:pop()``` and ```s:push()``` functions are based on the JavaScript functions of the same name (since Lua unfortunately does not have these functions), while ```pop``` removes something from the beginning of the table (ie the first index), ```push``` adds a value to the first index of the table.
This ```if``` statement in ```s:pop()``` I don't see why explain it because just read it and you understand what it's doing. The parameter in ```s:push()``` is to add our overlayer.

In short, these two functions are for ```overlay```, if you're not interested in that, forget about that part. The ```onActive``` function also applies in this case

```lua
function s:pop()
	table.remove(s.overlayer, 1)
	if #s.overlayer > 1 then
		s.s.scenes[1]:onActive()
	end
end

function s:push(overlay)
	table.insert(s.overlayer, 1, overlay)
	overlay:onActive()
end
```

And finally, ```s:update()``` and ```s:draw()```, there is no secret, they are just "drawing" and "updating" the scenes present in the table.
```lua
function s:update()
	s.scenes[s.current_scene]:update()
	for i, v in ipairs(s.overlayer)do
		v:update()
	end
end

function s:draw()
	s.scenes[s.current_scene]:draw()
	for i, v in ipairs(s.overlayer)do
		v:draw()
	end
end
```