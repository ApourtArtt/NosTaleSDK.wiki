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
- TLBSWidget still has some other data - I will not go into detail onto those ones
- Some widgets also have more data (for example, TLBSWidget does not have enough data to display an image or text)

For a technical point of view about TLBSWidget data structure, you can just reach out to [this page](https://github.com/ApourtArtt/NostaleWidget/blob/main/ClientModding/Api/DelphiClasses/TLBSWidget.h).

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
1) The parent (I will use `TGameRootWidget` in this example)
2) The widget (usually you start with a window, I will use a button in this example)

TO FINISH