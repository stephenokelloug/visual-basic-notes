# LESSON: Elements of a Visual Basic Application — Creating a GUI

---

## Lesson Objectives
By the end of this lesson, you should be able to:

1. Identify common objects used in a Visual Basic GUI.  
2. Design a simple interface using these objects.  
3. Write basic control statements (If, Select Case, For loops).  
4. Use data types and variables with the controls.  
5. Combine logic and GUI controls in a practical example.

---

## 🪟 1. What is a Visual Basic Application?

A **Visual Basic application** is built around a **Graphical User Interface (GUI)** that allows users to interact with controls like buttons, text boxes, labels, etc.

These elements are placed on a **Form**, which acts as the window of your program.

---

## 🧱 2. Common GUI Elements (Objects)

| Object | Description | Example |
|:--------|:-------------|:--------|
| **Label** | Displays static text. | “Enter your name:” |
| **TextBox** | Allows user input. | Enter name or number |
| **Button** | Performs an action when clicked. | “Submit”, “Exit” |
| **CheckBox** | Allows selection of multiple options. | “Subscribe”, “Accept Terms” |
| **RadioButton** | Allows selection of one option among many. | Gender: Male / Female |
| **ListBox** | Displays a list of items. | List of fruits |
| **ComboBox** | A drop-down list of options. | Select country |
| **PictureBox** | Displays images. | Logo or profile photo |
| **Timer** | Executes code at intervals. | Update time every second |

---

## 🧩 3. Example: Creating a Simple Form

### 🖥️ Design
Create a form named `Form1` and add:
- `Label1`: “Enter your name”
- `TextBox1`: user input
- `Button1`: “Greet Me”
- `Label2`: display the greeting

### 💻 Code
```vb
Public Class Form1
    Private Sub Button1_Click(sender As Object, e As EventArgs) Handles Button1.Click
        Dim name As String
        name = TextBox1.Text

        If name <> "" Then
            Label2.Text = "Hello, " & name & "! Welcome to Visual Basic."
        Else
            Label2.Text = "Please enter your name first."
        End If
    End Sub
End Class
```

---

## 🧠 4. Using CheckBox and RadioButton

### Example: Select Interests and Gender
```vb
Public Class Form2
    Private Sub Button1_Click(sender As Object, e As EventArgs) Handles Button1.Click
        Dim message As String = "You selected: "
        
        ' CheckBox selections
        If CheckBox1.Checked Then message &= "Reading "
        If CheckBox2.Checked Then message &= "Music "
        If CheckBox3.Checked Then message &= "Sports "

        ' RadioButton selection
        If RadioButton1.Checked Then
            message &= "and you are Male."
        ElseIf RadioButton2.Checked Then
            message &= "and you are Female."
        Else
            message &= "and you didn't select gender."
        End If

        MsgBox(message)
    End Sub
End Class
```

---

## 🧮 5. ListBox and ComboBox Example

```vb
Public Class Form3
    Private Sub Form3_Load(sender As Object, e As EventArgs) Handles MyBase.Load
        ComboBox1.Items.AddRange(New String() {"Uganda", "Kenya", "Tanzania"})
        ListBox1.Items.AddRange(New String() {"Apples", "Bananas", "Mangoes"})
    End Sub

    Private Sub Button1_Click(sender As Object, e As EventArgs) Handles Button1.Click
        Dim fruit As String = ListBox1.SelectedItem
        Dim country As String = ComboBox1.SelectedItem
        MsgBox("You selected " & fruit & " from " & country)
    End Sub
End Class
```

---

## 🕒 6. Timer Example

```vb
Public Class Form4
    Private Sub Form4_Load(sender As Object, e As EventArgs) Handles MyBase.Load
        Timer1.Interval = 1000  '1 second
        Timer1.Start()
    End Sub

    Private Sub Timer1_Tick(sender As Object, e As EventArgs) Handles Timer1.Tick
        Label1.Text = "Current Time: " & TimeOfDay
    End Sub
End Class
```

---

## 🖼️ 7. PictureBox Example

```vb
Public Class Form5
    Private Sub Button1_Click(sender As Object, e As EventArgs) Handles Button1.Click
        PictureBox1.Image = Image.FromFile("C:\Users\Public\Pictures\Sample Pictures\logo.png")
    End Sub
End Class
```

---

## 🧩 8. Control Statements & Data Types Recap

| Type | Example | Description |
|------|----------|-------------|
| Integer | `Dim age As Integer = 20` | Whole number |
| Double | `Dim price As Double = 5.99` | Decimal number |
| String | `Dim name As String = "John"` | Text |
| Boolean | `Dim isActive As Boolean = True` | True or False |

### Control Statements:
```vb
If...Then...Else
Select Case
For...Next
Do While
```

---

## 🧠 COURSEWORK / ASSIGNMENT

### 📝 Task 1:
Create a Visual Basic application with:
- A `TextBox` for name input  
- A `ComboBox` for selecting your favorite color  
- A `CheckBox` for “Subscribe to newsletter”  
- A `Button` that displays all selections in a message box  

### 📝 Task 2:
Add:
- A `Timer` that updates the current time every second.  
- A `PictureBox` that changes image when a button is clicked.

### 📝 Task 3:
Use an `If...Else` statement to display different greetings based on the selected color in the ComboBox.  
Example:  
- Red → “You chose a warm color!”  
- Blue → “Cool choice!”
