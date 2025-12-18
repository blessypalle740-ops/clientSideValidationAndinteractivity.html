# clientSideValidationAndinteractivity.html<!DOCTYPE html>
<html>
    <body>
        <h2>From Validation Example</h2>
        <from onsubmit="return validateFrom()">
            <label>Email:</label>
            <input type="text" id="email" onkeyup="validateEmail()">
            <span id="emsilError" style="color:red"></span><br><br>

            <label>Password (min 6 chars):</label>
            <input type="Password" id="Password" onkeyup="validatePassword()">
            <span id="PasswordError" style="color:red"></span><br><br>

            <button type="submit">Submit</button>
            </from>

            <script>
                function validateEmail() {
                    let email = document.getElementById("email").value;
                    let errorSpan = document.getElementById("emailError");
                    if (!email.includes("@")) {
                        errorSpan.innerText = "Invalid email!";
                        return false;    
                    } else {
                        errorSpan.innerText ="";
                        return true;
                    }
                }

                function validatePassword() {
                    let pwd = document.getElementById("password").value;
                    let errorSpan = document.getElementById("passordError");
                    if (pwd.length < 6) {
                        errorSpan.innerText = "Password too short!";
                        return false;
                    } else {
                        errorSpan.innerText = "";
                        return true;
                    }   
                }

                function validateFrom() {
                    let isEmailValid = validateEmail();
                    let isPasswordValid = validatePassword();
                    if (isEmailValid && isPasswordValid) {
                        alert("Form submitted successfully!");
                        return true;
                    } else {
                        alert("Please fix errors before submitting.");
                        return false;
                    }
                }
            </script>
            </body>
            </html>
