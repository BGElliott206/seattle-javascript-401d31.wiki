# Shallow Rendering API

Shallow rendering is useful to constrain yourself to testing a component as a unit, and to ensure that your tests aren't indirectly asserting on behavior of child components.

`shallow(node[, options]) => ShallowWrapper`

## Arguments

1. node (ReactElement): The node to render

2. options (Object [optional]):

options.context: (Object [optional]): Context to be passed into the component

options.disableLifecycleMethods: (Boolean [optional]): If set to true, componentDidMount is not called on the 

component, and componentDidUpdate is not called after setProps and setContext. Default to false.

options.wrappingComponent: (ComponentType [optional]): A component that will render as a parent of the node. It can be used to provide context to the node, among other things. See the getWrappingComponent() docs for an example. Note: wrappingComponent must render its children.

options.wrappingComponentProps: (Object [optional]): Initial props to pass to the wrappingComponent if it is specified.

options.suspenseFallback: (Boolean [optional]): If set to true, when rendering Suspense enzyme will replace all the lazy components in children with fallback element prop. Otherwise it won't handle fallback of lazy component. Default to true. Note: not supported in React < 16.6.

## Returns

ShallowWrapper: The wrapper instance around the rendered output.

