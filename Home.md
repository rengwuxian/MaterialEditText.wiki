## Features and Usage
1. **Basic**

  Just use `com.rengwuxian.materialedittext.MaterialEditText` instead of `EditText` in your layout xml. `MaterialEditText` has directly inherited `EditText`, so you don't have to change your java code.
  ```java
  <com.rengwuxian.materialedittext.MaterialEditText
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:hint="Basic"/>
  ```
  ![Basic](https://github.com/rengwuxian/MaterialEditText/blob/master/images/basic.jpg)
  
2. **Custom Base Color**

  Base color will be used as bottom line color, text color (reset alpha to 87%) and hint text color (reset alpha to 26%). You can use `app:baseColor` in xml or `setBaseColor()` in java code. If you haven't set a base color, black will be used.
  
  ```java
  app:baseColor="#0056d3"
  ```
  
  ![BaseColor](https://github.com/rengwuxian/MaterialEditText/blob/master/images/custom_base_color.jpg)
  
3. **Custom Primary Color**

  Primary color will be used as the activated bottom line color, highlight floating label color, and singleline ellipsis color. You can use `app:primaryColor` in xml or `setPrimaryColor()` in java code. If you haven't set a primary color, the base color will be used.
  
  ```java
  app:baseColor="#0056d3"
  app:primaryColor="#982360"
  ```
  
  ![PrimaryColor](https://github.com/rengwuxian/MaterialEditText/blob/master/images/custom_primary_color.jpg)
  
4. **Floating Label**

  There're 3 modes of floating label: `none`, `normal`, and `highlight`. You can use `app:floatingLabel` in xml or `setFloatingLabel()` in java code.
  
  normal:
  
  ```java
  app:floatingLabel="normal"
  ```
  
  ![FloatingLabel](https://github.com/rengwuxian/MaterialEditText/blob/master/images/floating_label.jpg)
  
  highlight:
  
  ```java
  app:floatingLabel="highlight"
  ```
  
  ![HighlightFloatingLabel](https://github.com/rengwuxian/MaterialEditText/blob/master/images/highlight.jpg)

  custom floating label text:
  
  ```java
  app:floatingLabelText="XXX"
  ```

  ![CustomFloatingLabelText](https://github.com/rengwuxian/MaterialEditText/blob/master/images/custom_floating_label_text.png)
  
5. **Single Line Ellipsis**

  Use `app:singleLineEllipsis=true` int xml or `setSingleLineEllipsis()` in java code to enable the ellipsis for when some texts scroll left. Touching the ellipsis jumps the cursor back to the beginning of the string. `android:singleLine` will be set true automatically when `app:singleLineEllipsis` is enabled.
  
  _NOTE: Single Line Ellipsis may increase the View's height to the bottom._
  
  ```java
  app:singleLineEllipsis="true"
  ```
  
  ![SingLineEllipsis](https://github.com/rengwuxian/MaterialEditText/blob/master/images/ellipsis.jpg)
  
6. **Max Characters**

  Use `app:maxCharacters` in xml or `setMaxCharacters()` in java code to set the max characters count. The bottom line will turn red when exceeding max characters. 0, as default, means no max characters. You can also customize the error color using `app:errorColor` or `setErrorColor()` in java code.
  
  NOTE: Max Characters may increase the View's height to the bottom.
  
  default error color:
  
  ```java
  app:maxCharacters="10"
  ```
  
  ![MaxCharacters](https://github.com/rengwuxian/MaterialEditText/blob/master/images/max_characters.jpg)
  
  custom error color:
  
  ```java
  app:maxCharacters="10"
  app:errorColor="#ddaa00"
  ```
  
  ![CustomErrorColor](https://github.com/rengwuxian/MaterialEditText/blob/master/images/custom_error.jpg)

7. **Helper Text and Error Text**

  ![HelperTextAndErrorText](https://github.com/rengwuxian/MaterialEditText/blob/master/images/helper_text_and_error_text.jpg)

  helper text:

  ```java
  app:helperText="Integer"
  ```

  error text:

  just use original `setError(CharSequence error)` in java code.

  regex check:

  ```java
  validationEditText.isValid("\\d+");
  ```

  regex validate with error text setting:

  ```java
  validationEditText.validate("\\d+", "Only Integer Valid!");
  ```

8. **Custom accent typeface**

  floating label, error/helper text, character counter, etc.

  ```java
  app:accentTypeface="fonts/Roboto-LightItalic.ttf"
  ```

  ![CustomAccentTypeface](https://github.com/rengwuxian/MaterialEditText/blob/master/images/custom_accent_typeface.png)

9. **Hide Underline**

  ```java
  app:hideUnderline="true"
  ```

  ![HideUnderLine](https://github.com/rengwuxian/MaterialEditText/blob/master/images/hide_underline.png)

10. **Validation**

  This will automatically show the error text.

  One-off validation:

  ```java
  et.validateWith(new RegexpValidator("Only Integer Valid!", "\\d+"));
  ```

  Complex:
  ```java
  et.addValidator(new CustomValidator1())
        .addValidator(new CustomValidator2())
        .addValidator(new RegexpValidator("Only Integer Valid!", "\\d+"));
  ```

## AutoCompleteTextView support

Just use `MaterialAutoCompleteTextView` instead of `MaterialEditText`.