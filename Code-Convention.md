Welcome to the Project-Famili wiki!

# Source File Convention
## File 
In general, the name of a source file best describes the primary entity that it contains.

`Naming`: a file that contains a single type must have the same name as the type does.

`Extension naming`: A file that extends an existing type with protocol conformance is named with a combination of the type name and the protocol name, joined with a plus (+) sign. **Example**: _MyType+MyProtocol.swift_.

## Type, Variable, and Function Declarations
In general, most source files contain only one top-level type, especially when the type declaration is large. Exceptions are allowed when it makes sense to include multiple related types in a single file. For example:
* A class and its delegate protocol may be defined in the same file.
* A type and its small related helper types may be defined in the same file. This can be useful when using fileprivate to restrict certain functionality of the type and/or its helpers to only that file and not the rest of the module.

The order of types, variables, and functions in a source file, and the order of the members of those types, can have a great effect on readability. However, there is no single correct recipe for how to do it; different files and different types may order their contents in different ways.

What is important is that each file and type uses some logical order, which its maintainer could explain if asked. For example, new methods are not just habitually added to the end of the type, as that would yield “chronological by date added” ordering, which is not a logical ordering.

When deciding on the logical order of members, it can be helpful for readers and future writers (including yourself) to use // MARK: comments to provide descriptions for that grouping. These comments are also interpreted by Xcode and provide bookmarks in the source window’s navigation bar. (Likewise, // MARK: - , written with a hyphen before the description, causes Xcode to insert a divider before the menu item.) For example:

	class MovieRatingViewController: UITableViewController {

		// MARK: - View controller lifecycle methods
		override func viewDidLoad() {
			// ...
		}

		override func viewWillAppear(_ animated: Bool) {
			// ...
		}

		// MARK: - Movie rating manipulation methods
		objc private func ratingStarWasTapped(_ sender: UIButton?) {
			// ...
		}

		@objc private func criticReviewWasTapped(_ sender: UIButton?) {
			// ...
		}
	}

`Variable Naming`: variables are _lowerCamelCase_

## Overloaded Declarations
When a type has multiple initializers or subscripts, or a file/type has multiple functions with the same base name (though perhaps with different argument labels), and when these overloads appear in the same type or extension scope, they appear sequentially with no other code in between.

## Extensions
Extensions can be used to organize functionality of a type across multiple “units.” As with member order, the organizational structure/grouping you choose can have a great effect on readability; you must use some logical organizational structure that you could explain to a reviewer if asked.

# General Convention
## Braces
In general, braces follow Kernighan and Ritchie (K&R) style for non-empty blocks with exceptions for Swift-specific constructs and rules:
* There is no line break before the opening brace "{", unless required by application of the rules in Line-Wrapping.
* There is a line break after the opening brace "{", except: 
	1. in closures, where the signature of the closure is placed on the same line as the curly brace, if it fits, and a line break follows the in keyword.
	2. where it may be omitted as described in One Statement Per Line.
	3. empty blocks may be written as {}.
* There is a line break before the closing brace "}", except where it may be omitted as described in One Statement Per Line, or it completes an empty block.
* There is a line break after the closing brace "}", if and only if that brace terminates a statement or the body of a declaration. For example, an else block is written } else { with both braces on the same line.

## Semicolons

Semicolons (;) are not used, either to terminate or separate statements.
In other words, the only location where a semicolon may appear is inside a string literal or a comment.

	func printSum(_ a: Int, _ b: Int) {
  		let sum = a + b
  		print(sum)
	}

	func printSum(_ a: Int, _ b: Int) {
  		let sum = a + b;
		  print(sum);
	}
## One Statement Per Line

There is at most one statement per line, and each statement is followed by a line break, except when the line ends with a block that also contains zero or one statements. Examples:

>		guard let value = value else \{ return 0 \}

>		defer { file.close() }

>		switch someEnum {
>			case .first: return 5
>			case .second: return 10
>			case .third: return 20
>		}

>		let squares = numbers.map { $0 * $0 }

>		var someProperty: Int {
>  			get { return otherObject.property }
>  			set { otherObject.property = newValue }
>		}

>		var someProperty: Int { return otherObject.somethingElse() }

>		required init?(coder aDecoder: NSCoder) { fatalError("no coder") }

Wrapping the body of a single-statement block onto its own line is always allowed. Exercise best judgment when deciding whether to place a conditional statement and its body on the same line. For example, single line conditionals work well for early-return and basic cleanup tasks, but less so when the body contains a function call with significant logic. When in doubt, write it as a multi-line statement.
