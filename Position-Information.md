#### Raw Position Information ####
- **Name**: {*animal*}pos{*day*}.mat
- **Description**: Raw position data collected from the ccd camera.

#### Position Information ####
- **Name**: {*animal*}pos{*day*}.mat
- **Description**: Position of animal on track. Derived from the rawpos data structures. Timestamps are in seconds.
- **Format**:
    - 1 x {*Number of days*}
        - 1 x {*Number of epochs*}
            - position structure
                - arg: arguments used to derive the position structure from the rawpos information
                - descript: description of the data in the position structure
                - fields: labels for the data array
                - data: array with field labels
                    - time: time in session in seconds
                    - x: x-position of animal (cm)
                    - y: y-position of animal (cm)
                    - dir: head-direction of animal
                    - vel: velocity of animal (cm / s)
                    - x-sm: smoothed x-position of animal (cm)
                    - y-sm: smoothed y-position of animal (cm)
                    - dir-sm: smoothed head-direction of animal
                    - vel-sm: smoothed velocity of animal (cm / s)
                - cmperpixel: - centimeters per pixel, scales the ccd camera pixels to centimeters

#### Linearized Position Information ####
- **Name**: {*animal*}linpos{*day*}.mat
- **Description**: Gives the animal's distance from a well (either at the starting position well or at the end of one of the arms). Derived from the pos data structure.
- **Format**: