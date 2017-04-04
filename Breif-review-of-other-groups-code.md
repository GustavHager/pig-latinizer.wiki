We reviewed the Pig Translator written by David Mattos, Piergiuseppe Mallozzi, Rebbeka Wohlrab
https://github.com/pierg/wasp-secourse-lund

Their code is extremely easy to build, run and test since it is written in Python and the only requirement is Python 3.2 or higher.

The code is generally well structured and simple to read, however failing to do so for such a trivial project is probably harder than it is to structure it well by mistake. The structure makes it convenient to do unit testing, however there is really only one module so again this would be hard to miss.
The translator handles single and multiple words from the command line or from a file. It also handles words ending with punctuation. There are 5 unit tests defined which covers most but not all features implemented. There is no test for punctuation.

As is often the case (?), the tests cover the inputs you expect and design for. We found that it crashes (for the unexpected (?)) when provided with only a single consonant letter, this is a bit non-robust. Overall, we found the implementation somewhat sparse; it does not handle capital letters or words beginning with three consonants correctly, but it fulfills the basic requirements in the assignment. We submitted a pull request for one of the missing cases (words starting with "th").

