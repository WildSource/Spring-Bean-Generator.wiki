1. 1. * Welcome to the Spring-Bean-Generator wiki!

Usage: (suppose the bean we want to generate is named eternity) (all bean name must be capitalized when used as a parameter to the jar)

-h, --help -> Show this help message and exit. (shows up also if you provide no parameters)

-V, --version -> Print version information and exit.

controller -> generate a spring boot controller.
 · -r, --rest -> add @RestController annotation.
 · -m, --mapping -> adds a @RequestMapping annotations, if no args are feeded it defauls to "/".
 · -g, --get -> adds the @GetMapping annotations with an empty method.
 · --post -> adds @PostMapping annotations with an empty method.
 · --put -> adds @PutMapping annotations with an empty method.
 · -d, --delete -> adds @DeleteMapping annotations with an empty method.

Base usage example: java -jar sgb.jar controller Eternity

Option usage example: java -jar sgb.jar controller --put Eternity



service -> generate a spring boot service.

Usage example: java -jar sgb.jar service Eternity



repository -> generate a spring boot repository.

Usage example: java -jar sgb.jar repository Eternity



new -> generate a default controller, service and repository.

Usage example: java -jar sgb.jar new Eternity



