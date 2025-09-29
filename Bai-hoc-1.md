# 📘 Bài học : PHP và Laravel

[text](url)
User Story 1:

The goal was to understand the foundational syntax of PHP and its usage in writing dynamic and efficient PHP code.

Key Points Covered:

PHP Tags: PHP code is enclosed within tags, and = ?> for short echo syntax.

Variables: Variables in PHP begin with the $ symbol, followed by the variable name.

Statements & Semicolons: PHP statements end with semicolons (;), signaling the end of an instruction.

Data Types: PHP supports a variety of data types, including strings, integers, booleans, arrays, and objects.

Control Structures: If-else, loops (for, while, foreach), and switch statements were also discussed.

Functions: Functions are defined using the function keyword followed by a name and parentheses for parameters.

``<?php
$say = "hello";

<?php``

namespace App\Http\Controllers;

use Illuminate\Http\Request;

class testController extends Controller
`{
    public function index(){

        $hang = "Hang say Hello";
        echo $hang;
    return view('testView');
    }
    
}`

