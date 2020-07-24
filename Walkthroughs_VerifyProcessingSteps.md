# Verify Re-Referencing #
Check the re-reference process by plotting the data within the same time frame. Filtered data is shown on the top panel, re-referenced data in the middle, and the common reference on the bottom. 

### Store Data and Set Time Variables ### 
```w(matlab)
dataCAR = cell(3, 4); % Creates a cell array to store values
fs = blockObj.SampleRate; % Returns sample rate
s = linspace(300 * fs, 301 * fs, fs); % Makes an array of your chosen time frame
x = linspace(300, 301, fs); % Sets x-axis for plots
```

### Access Data and Plot Multiple Axis in the Same Figure ### 
```w(matlab)
for i = 1:4 % Arbitrarily set for 4 figures
    ch = i * 12; % Randomly samples every 12th channel
    assignCell = (i * 3) - 2; % Sets indexing value for cell array
    extFilt = blockObj{'filt', ch, s}; % Extracts filtered data
    dataCAR{assignCell} = extFilt{1, 1}; % Assigns it to the first 	cell of the column
    extCAR = blockObj{'car', ch, s}; % Extracts CAR data
    dataCAR{(assignCell + 1)} = extCAR{1, 1}; % Assigns it to the second cell of each column
    if i <= 2 % Loads the correct reference file
        load ('CAR_P1_Ch_REF.mat');
    else
        load ('CAR_P2_Ch_REF.mat');
    end
    extRef = data(300 * fs : 301 * fs); % Subsamples the reference data to the same time frame
    extRef = extRef(1:fs); % Trims reference data to match vector length
    dataCAR{(assignCell + 2)} = extRef; % Assigns it to the last cell of the column 
    figure % Creates a new figure
        for n = 1:3
            plCAR = dataCAR(n, i); % Goes through and extracts data down the column
            plCAR = plCAR{1, 1};
            subplot(3, 1, n); % Creates a figure with three subplots
            plot(x, plCAR); % Plots data
        end
end
```