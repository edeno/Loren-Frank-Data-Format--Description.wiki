#### Tetrode Information ####
- **Name**: {*animal*}tetinfo.mat
- **Description**: Gives basic information about each tetrode such as the depth and number of neurons recorded, lists the valid electrodes
- **Format**:
    - 1 x {*Number of days*} Matlab-cell
        - 1 x {*Number of epochs*} Matlab-cell
            - 1 x {*Number of tetrodes*} Matlab-cell
                - Tetrode Matlab-structure
                    - depth: depth of electrode
                    - numcells: number of neurons recorded
                    - descrip: Identifies the type of tetrode - riptet, {brain_area}REF
                    - area: brain area

#### EEG information (aka LFP Information) ####
- **Name**: {*animal*}eeg{*day*}-{*epoch*}-{*tetrode*}.mat
- **Description**: Gives the recorded local field potential for a tetrode.
- **Format**:
    - 1 x {*Number of epochs*} Matlab-cell
        - 1 x {*Number of tetrodes*} Matlab-cell
            - EEG Matlab-structure
                - descript - timestamps in hrs:min:sec
                - fields - fields of data array
                - starttime - in seconds
                - samprate - sampling rate in Hz
                - data - data array with columns corresponding to fields
                - depth - depth of electrode

#### EEG ground information (aka LFP Ground Information) ####
- **Name**: {*animal*}eeggrnd{*day*}-{*epoch*}-{*tetrode*}.mat
- **Description**: Gives the LFP for a given ground tetrode (Ground wire located in the corpus collosum)
- **Format**:
    - 1 x {*Number of epochs*} Matlab-cell
        - 1 x {*Number of tetrodes*} Matlab-cell
            - EEG Matlab-structure
                - descript - timestamps in hrs:min:sec
                - fields - fields of data array
                - starttime - in seconds
                - samprate - sampling rate in Hz
                - data - data array
                - depth - depth of electrode