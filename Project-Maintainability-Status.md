Perceived maintainability status: 4

The project has overall good documentation with active and responsive maintainers. The code is well-structured and documented. A type system is also used in most codebase.

During the implementation of the first fix, we noticed that the interface for the Curriculum type did not exist, and each part of the system that needed to use the Curriculum would create a separate interface with the attributes it would need.

The main improvement that could be implemented on the codebase is to have a single and complete definition of the Curriculum type used across the entire codebase. This way, it would avoid redundant code and improve static type validations.


