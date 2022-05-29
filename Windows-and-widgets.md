Whatever you want to do, from modifying a window or a widget (its logic or its look) to create your own will require to have a good understanding of programming and of some GUI concept (child, parent, layer, ...)\
While the last point will be explained in this tutorial, I don't think a beginner in C++ will be successful with this part, at least quickly.

# First, let's define what I mean by "window" and "widget"
Log in, select your character and then click on 'P'. A window appears, it is the whole character summary: his attack, his resistance, etc.\
This is basically what I call "window".\
Widget is, to be straight, everything. Your character image at the top left is a widget, the close button at the top right is a widget, the text is widget, even the window is a widget, in fact.

![Window and Widgets](https://user-images.githubusercontent.com/47370292/170847407-338def94-7e90-4c7d-a9c7-ed5d95c31520.png)

In red, the window (which is a widget, there are not 4 but 5 bordered widgets!)\
In blue, __some__ widgets. If I had to border every widget, we would not see anything, actually. This page is composed of more than 400 widgets at the time I am writing.

This leads me to another topic which is child and parent.

# Child and Parent
A child is a widget in and owned (I will come to that term later) by another widget, which is its parent.
Let's make a tree of what the above screenshot looks like:
```mk
Red_1
|_ Blue_2 (Blue_2 is in and owned by Red_1)
   |_ Blue_1 (Blue_1 is in and owned by Blue_2)
   |_ Blue_3 (Blue_3 is in and owned by Blue_2)
   |_ Blue_4 (Blue_4 is in and owned by Blue_2)
```
In other term:\
Red_1 is the parent of Blue_2.\
Blue_2 is Red_1's child and Blue_1, Blue_3, Blue_4's parent.\
Blue_1, Blue_3, Blue_4 are Blue_2's children and have no child.

An important detail is: the window (Red_1) is inside a widget. This widget is named `TGameRootWidget`. Even though it is not technically true, you can think of him as the parent of __every__ widgets. In fact, if you hide this widget, you will have a black screen.

# How a widget is described
A widget is just a collection of really simple data. Let's take the simplest widget: [TLBSWidget](https://github.com/ApourtArtt/NostaleWidget/blob/main/ClientModding/Api/DelphiClasses/TLBSWidget.h).\
It has really few data:
- Parent : in case of Blue_2, it would be Red_1
- Border : which is where the widget is displayed and how much space (width and height) it takes
- Visible : whether or not the widget is visible
- Children : in case of Blue_2, it is Blue1, Blue_3, Blue_4
- `TLBSWidget` still has some other data - I will not go into detail onto those ones
- Some widgets also have more data (for example, TLBSWidget does not have enough data to display an image or text)

For a technical point of view about `TLBSWidget` data structure, you can just reach out to [this page](https://github.com/ApourtArtt/NostaleWidget/blob/main/ClientModding/Api/DelphiClasses/TLBSWidget.h).

Since child and parent never leaves us for a long time, you also have to know that types of widget also have parent and children.\
For example, `TLBSWidget` is `TObject`'s child (which is not a widget!) and is the parent of every widget.\
It means that, once you master `TLBSWidget`, you master a little bit every widgets.\
If I pick another widget: TEWLabel, which is Blue_3 on the screenshot, it has for parent `TEWControlWidgetEX` which has for parent `TEWControlWidget` which has for parent `TLBSWidget` (which has for parent `TObject`)
```mk
TObject
|_ TLBSWidget
   |_ TEWControlWidget
      |_ TEWControlWidgetEX
         |_ TEWLabel
```
It means that, in order to master `TEWLabel`, you will need to master `TLBSWidget`, `TEWControlWidget` and `TEWControlWidgetEX`.
Since `TEWControlWidget` is `TLBSWidget`'s child, there will not be that much differences between them, same for `TEWControlWidgetEX` and `TEWControlWidget`, etc.

# How to create a widget
Let's move to the ~fun~ stuff.\
In order to create a widget, you will need two things:
1) The parent
2) Which widgets you want to add

What we will create is this [simple window](https://user-images.githubusercontent.com/47370292/170869551-b5674a1f-df5d-4eab-9180-114f75c151a1.mp4).
1) The parent will be `TGameRootWidget`: we can access it in `Example` through `ntWidgetHandler->getGameRootWidget()`.
2) - Main window: `TEWCustomFormWidget`
    - Title bar: `TEWCaptionBar` (parent: Main window)
    - Click me!: `TEWLabel` (parent: Main window)
    - Ratufu button: `TEWGraphicButtonWidget` (parent: Main window)

```mk
TGameRootWidget
|_ Main window
   |_ Title bar
   |_ Click me!
   |_ Ratufu button
```

## Create the structure
It is good practice to create your own class for your widget.\
For at least two reasons:
- Organization purpose (it is clearer to have a class that defines the window you're creating than writing it in `Example` class, for example)
- Callback collision (I will come to that later)

Once the class (which I will call ExampleRatufuWidget) is created, add a public function `[[nodiscard]] bool Initialize(TLBSWidget* Parent);`.\
This will be the entry point of the widget, it is planned to use it that way:
```cpp
// Example class
bool Example::beforeRun()
{
    if (!ratufuWidget.Initialize(ntWidgetHandler->getGameRootWidget()))
        return false;

    return true;
}

// ExampleRatufuWidget class
bool ExampleRatufuWidget::Initialize(TLBSWidget* Parent)
{
    if (Parent == nullptr)
        return false;

    // This is where we are going to write the widget structure

    return true;
}
```

Once the structure is set up, we can begin by writing the main window (which is a `TEWCustomFormWidget`).\
Let's first take a look at its constructor [here](https://github.com/ApourtArtt/NostaleWidget/blob/main/ClientModding/Api/DelphiClasses/TEWCustomFormWidget.h).\
There are actually two constructors. The one having for first argument `int VTable` should be ignored, we need to use the second one: `TEWCustomFormWidget(TLBSWidget* Parent, Border Border, ImageData ImageData, ImagePadding ImagePadding)`.\
We need:
- A parent (TGameRootWidget for the main window, and the main window for the button, text, title bar)
- A border (it describes where the widget is, and its size): I chose a size of 150x150 for ease
- An ImageData (I will keep one sprite for this example)
  - An image name: [Onex](https://github.com/Pumba98/OnexExplorer) is your best friend, open up NStpuData with it and take a look at the image id at the left, this is the name we need to remember. In this example case, it will be `1593835577`.
  - The size of the image above, which is 512x512 in our case. Increasing it will zoom on the image, decreasing it will unzoom. Those values are used for scale.
  - A PictureDisplayer, which is just a collection of PictureView - in order to avoid confusion, I will use only one image there, but keep in mind that since the widget I am using has a size of 111x118 and I am making the widget 150x150, there will be some pixelization.
    - A PictureView requires the same data has border: top left x, top left y, width and height
- An ImagePadding (I will completely ignore it in this example)

Let's move to code the `TEWCustomFormWidget` structure.

## The main window - TEWCustomFormWidget
```cpp
TEWCustomFormWidget* form = new TEWCustomFormWidget(
    Parent,
    Border(0, 0, 150, 150),
    ImageData(1593835577, 512, 512, new PictureDisplayer({
        PictureView(?, ?, ?, ?)
    })),
    ImagePadding(0, 0, 0, 0, 0, 0) // I ignore it for this tutorial
);
```
We need to retrieve the values for PictureView. Export `1593835577` which is in `NStpuData_XX01.NOS`, open it with Paint.\
Select the top left of the widget and go to the bottom right, like this:

![Paint](https://user-images.githubusercontent.com/47370292/170871248-c3bd1b8e-841f-48ee-8e8c-b72146bcd2ae.png)

We have top left x: 1, top left y: 126, width: 111, height, 118.
```cpp
TEWCustomFormWidget* form = new TEWCustomFormWidget(
    Parent,
    Border(0, 0, 150, 150),
    ImageData(1593835577, 512, 512, new PictureDisplayer({
        PictureView(1, 126, 111, 118)
    })),
    ImagePadding(0, 0, 0, 0, 0, 0) // I ignore it for this tutorial
);
```
You can compile, inject in NosTale and... Nothing shows up. This is because we are missing two extra steps:
- We told the child who is its parent, but we have not told the parent who is his child.
- We did not ask the renderer to show it up. Let's add it.

```cpp
TEWCustomFormWidget* form = new TEWCustomFormWidget(
    Parent,
    Border(0, 0, 150, 150),
    ImageData(1593835577, 512, 512, new PictureDisplayer({
        PictureView(1, 126, 111, 118)
    })),
    ImagePadding(0, 0, 0, 0, 0, 0) // I ignore it for this tutorial
);

Parent->addWidget(form); // Tells the parent to add a child
form->setVisible(true); // Tells the renderer to actually display the form.
```
If we compile and inject...\
![The widget show up in game](https://user-images.githubusercontent.com/47370292/170871453-0d5924c3-3639-46f7-8802-fdcdaa6cd5eb.png)

We now need to add the other widgets.

## The "Click me!" label - TEWLabel
We again need to take a look at its constructor: `TEWLabel(TLBSWidget* Parent, Border Border, TextStyle TextStyle, TextPosition TextPosition)`.\
We can recognize two elements we already experimented: Parent and Border.\
TextStyle will describe how the text should render (font style, shadow, shadow color, font color, alignment).\
TextPosition will describe where the text should be.\
Again, take a look at TextStyle and TextPosition constructors too.

The widget will look like this:

```cpp
TEWLabel* label = new TEWLabel(
    form,
    Border(45, 125, 110, 145),
    TextStyle(?/*font*/, ?/*shadow*/, Bgra(shadow_blue, shadow_green, shadow_red, shadow_alpha), Bgra(text_blue, text_green, text_red, text_alpha), /*alignment*/),
    TextPosition(?, ?, ?, ?, new AString(L"Click me!"), true/*Whether the text itself should be visible*/)
);
```

- font: The best way is to change the value in order to experiment with it - I chose 3
- shadow: I chose `TextShadowOrientation::ShadowTopLeft`, you can just type `TextShadowOrientation::` and watch the propositions.
- shadow color: I chose 0, 255, 255, 127
- font color: I chose 255, 0, 0, 255
- alignment: I chose `TextAlignment::CenteredCentered`, same as above, you can type `TextAlignment::` and watch the propositions.
- text position: the four first value can be interpreted as a Border - note that 0,0 will refer to the top left border. 0,0 will be at 45,125, from a "window" perspective

```cpp
TEWLabel* label = new TEWLabel(
    form,
    Border(45, 125, 110, 145),
    TextStyle(3, TextShadowOrientation::ShadowTopLeft, Bgra(0, 255, 255, 127), Bgra(255, 0, 0, 255), TextAlignment::CenteredCentered),
    TextPosition(0, 0, 66, 15, new AString(L"Click me!"), true)
);
// Don't forget to add it to its parent, which is not TGameRootWidget, but form !!
form->addWidget(label);
// and to show it
label->setVisible(true);
```

![Window with label](https://user-images.githubusercontent.com/47370292/170872356-065ddc1e-1879-447a-af16-e0483920e650.png)

Let's move on to the title bar.

## The title bar - TEWCaptionBar
As always, take a look at its constructor: `TEWCaptionBar(TLBSWidget* Parent, Border Border, Bgra Bgra, TextStyle TextStyle, TextPosition TextPosition, GhostBorder GhostBorder = GhostBorder())`.\

(Actually I can't remember what `GhostBorder` was supposed to do, as far as I remember it's used in order to add padding to the `TEWCaptionBar` - I will ignore it in this tutorial)

Since most of the structure are now known, we can go straight to the result:
```cpp
TEWCaptionBar* captionBar = new TEWCaptionBar(
    form,
    Border(0, 0, 150, 35), Bgra(255, 255, 0, 127),
    TextStyle(3, TextShadowOrientation::ShadowBottom, Bgra(255, 255, 0, 127), Bgra(255, 0, 0, 255), TextAlignment::CenteredCentered),
    TextPosition(0, 0, 150, 25, new AString(L"Titlebar"), true)
);
form->addWidget(captionBar);
captionBar->setVisible(true);
```

![title bar added](https://user-images.githubusercontent.com/47370292/170872604-a4d73410-f2bd-4b14-9f75-fdff1327348f.png)
Note: it does not stick to the top left border of the window: it means I was able to move it!

## The Ratufu button
Here goes the not funny stuff.\
It is a two steps process:
1) Create the button widget
2) Create the function triggered on click

### The button widget itself
Again, the constructor: `TEWGraphicButtonWidget(TLBSWidget* Parent, Border Border, Bgra ButtonBgra, ImageData ButtonImages, ImagePadding ImagePadding, Callback Callback, char Unknown15, int8_t NbUsablePictureViews, int VTable = ClassSearcher::GetClassInfoFromName("TEWGraphicButtonWidget").GetVTable())`.\
Ignore the last parameter `int VTable = ClassSearcher::GetClassInfoFromName("TEWGraphicButtonWidget").GetVTable()`.\
There are three new data:
1) `Callback`: it is the function(s) triggered on click (left, right) - Only left will be triggered in this example.
The usage is simple: `Callback(function, 0)` - Let's ignore the second argument for this tutorial
2) `Unknown15`: I am not sure of what it is - I just try to change the value and see which is the best - 2 in our case. The range seems to be 0~5.
3) `NbUsablePictureViews`: This is the number of different images - even though it is technically wrong, you can assume it is the size of the `PictureDisplayer` (in `ImageData`) list - 3 in our case.

First, let's chose the images we want for each state:\
![image](https://user-images.githubusercontent.com/47370292/170873014-9272f6c0-7b15-4172-99cc-765cebe0a132.png)\
They are stored in `1593835780` and the image size is 512x512. We need to make the Paint technique in order to retrieve the image coordinates, and we are left with:
```cpp
TEWGraphicButtonWidget* button = new TEWGraphicButtonWidget(
  form,
  Border(30, 30, 90, 90),
  Bgra(255, 255, 255, 255),
  ImageData(1593835780, 512, 512, new PictureDisplayer({
    PictureView(32, 2, 120, 200),
    PictureView(176, 2, 158, 200),
    PictureView(340, 2, 169, 200)
  })),
  ImagePadding(0, 0, 0, 0, 0, 0),
    Callback(ratufuLeftClick, 0),
    2, 3
  );
form->addWidget(button);
button->setVisible(true);
```

You will not be able to compile because `ratufuLeftClick` does not exist. Let's create it.

### Function triggered
You will need to add a function outside of `ExampleRatufuWidget::Initialize`:
```cpp
void _fastcall testFunc(TLBSWidget* Parent, TLBSWidget* Child)
{
    Logger::Log("Ratufu clicked!");
}
```
Note: I hope to improve it, as you can see, the function is outside of `ExampleRatufuWidget` class, which can lead to some issues, such as accessing member functions/variables. It is still possible, but not well designed.

You can now compile and see the result, which was shown at the beginning of this tutorial.

If you need to have access to a member function or variable, you have multiple possibilities:
- Get rid of the OOP paradigm (this would require a whole tutorial)
- Store the member globally in `ExampleRatufuWidget`, in an anonymous namespace (to avoid name collision, I talked about it earlier):
  ```cpp
  namespace
  {
    type* name;
  }
  ```
- Store the function in a `std::function<...>` and store this function globally (still, in an anonymous namespace):
  ```cpp
  namespace
  {
    std::function<...> name;
  }
  ```

You can find the final result at the root of the project.