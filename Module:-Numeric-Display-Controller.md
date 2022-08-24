# Summary

The Numeric Display Controller (NDC) is an interface that allows for match information to be shown on a set of 7-segment displays. 

# Operating Principle

The NDC is a simple module that allows for any set of common-anode 7-segment displays to be connected to the system, to show numerical match timing information. The module is designed to be content- and display-agnostic, such that different sizes and styles of displays can be used for different information. For instance, most events will want a large in-cage display that shows the time left in the match, and some events may want a smaller display mounted by each competitor that shows how long there is left in a count-out. The hardware to drive both of these displays is very similar, so rather than making 2 (or 3, or 4, or...) unique modules for each size of display and content that is desired, a single all-purpose module was developed. The disadvantage to such an approach is that the Display Controller cannot be directly integrated with the desired digit display, there needs to be an intermediate electrical connection. To simplify this intermediate connection, a standard IDC connector was chosen for connecting to each digit, and a set of adapter PCBs for commonly used displays is included with this project. 

Each LED segment is driven by a constant-current voltage-boosting LED driver. This provides a fixed 20mA at 27V to the attached segment.

The 

# Development Status

In Progress, slated for deployment in Generation 1.

# Images