# SWIFT input files and I/O map

## Table 1. Input groups in file_cio.swf

The filenames below are the names configured in the example. SWIFT reads the groups and filename slots in the order shown.

| Group | Files in read order |
| --- | --- |
| BASIN | `object.cnt`, `object_prt.swf`, `constituents.cs` |
| CLIMATE | `precip.swf` |
| CONNECT | `hru.con`, `rout_unit.con`, `aquifer.con`, `chandeg.con`, `reservoir.con`, `recall.con`, `outlet.con` |
| CHANNEL | `chan_dat.swf`, `chan_dr.swf` |
| RESERVOIR | `res_dat.swf`, `res_dr.swf` |
| ROUT_UNIT | `rout_unit.def`, `rout_unit.ele` |
| HRU | `hru_dat.swf`, `hru_exco.swf`, `hru_wet.swf`, `hru_bmp.swf`, `hru_dr.swf` |
| RECALL | `recall.swf` |
| AQUIFER | `aqu_dr.swf` |
| LS_UNIT | `ls_unit.def`, `ls_unit.ele` |

## Table 2. Contents of the SWIFT input files

| File | Contents and use |
| --- | --- |
| `object.cnt` | Basin name and areas, followed by counts of each spatial object type. SWIFT opens this fixed filename before reading the file index. |
| `object_prt.swf` | Optional list of objects and hydrograph components to report, with a filename for each selected output. |
| `constituents.cs` | Lists pesticides, pathogens, metals, and salts. The filename slot is read, and the entry point does not call the constituent-list reader. |
| `precip.swf` | Mean annual precipitation and potential evapotranspiration in millimeters by weather station. The code matches station names in the connection files. |
| `hru.con`, `rout_unit.con`, `aquifer.con`, `chandeg.con`, `reservoir.con`, `recall.con`, `outlet.con` | Define objects and their downstream connections. Each link specifies the receiving object, hydrograph component, and fraction routed. |
| `chan_dat.swf` | Two blocks of channel data. The first contains geometry, hydraulic properties, and bed and bank material properties. The second contains sediment, floodplain, and nutrient parameters. |
| `chan_dr.swf` | In-stream delivery ratios. SWIFT reads these values and computes a routing term that is omitted from channel outflow. |
| `res_dat.swf` | Reservoir areas and storage volumes at the principal and emergency spillways. Principal-spillway area is used for precipitation and evaporation. Principal-spillway storage is used to calculate trapping. |
| `res_dr.swf` | Reservoir trapping factors. SWIFT reads these values. The trapping calculation uses storage volume and inflow. |
| `rout_unit.def` | Defines routing units and lists their members. |
| `rout_unit.ele` | Identifies member objects and specifies contribution fractions and delivery-ratio names. The routing calculation uses the contribution fractions and applies no delivery-ratio adjustment. |
| `hru_dat.swf` | HRU identification, land use, slope, soil group, and flags for surface storage and routing across the HRU. |
| `hru_exco.swf` | Water-yield ratios and sediment and nutrient concentrations for total flow, percolation, surface runoff, lateral flow, and tile flow. The record layout depends on the version. |
| `hru_wet.swf` | HRU wetland areas and storage volumes. The wetland calculation uses principal-spillway storage. |
| `hru_bmp.swf` | Best management practice factors by flow component. Data rows access an unallocated array in the checked versions. |
| `hru_dr.swf` | Delivery ratios for routing across HRUs. In the checked versions, data rows and the HRU routing flag `dr = y` lead to access of an unallocated array. |
| `recall.swf` | Index of external flow and constituent loads, including point sources. Each entry gives the source name, type, and data filename. |
| `aqu_dr.swf` | Aquifer delivery factors in hydrograph field order. |
| `ls_unit.def` | Defines landscape reporting units and lists their members. |
| `ls_unit.ele` | Identifies landscape reporting elements and their contribution fractions. Basin reporting accesses these elements when HRUs are present. |

The source defaults for `chan_dat.swf`, `chan_dr.swf`, and `aqu_dr.swf` are `cha_dat.swf`, `cha_dr.swf`, and `aqu_dat.swf`. The optional `chan_div.swf` sits outside `file_cio.swf` and gives the channel number and withdrawal fraction.

## Table 3. Channel parameters in chan_dat.swf

After the title and header, SWIFT reads all geometry and material rows, followed by all sediment and nutrient rows. The fields below follow the read order in each block.

| Field | Geometry and material properties | Units |
| --- | --- | --- |
| `id` | Channel number matching `chandeg.con` | — |
| `name` | Channel name. The connection file supplies the name used in routing. | — |
| `order` | Stream order, available as a calibration condition | — |
| `chw` | Channel width | m |
| `chd` | Channel depth | m |
| `chs` | Channel slope | m/m |
| `chl` | Channel length | km |
| `chn` | Channel Manning roughness coefficient | — |
| `chk` | Channel-bed hydraulic conductivity | mm/h |
| `cherod` | Channel erodibility parameter | — |
| `cov` | Tree-related bank cohesion factor | — |
| `sinu` | Channel sinuosity, measured as channel length divided by straight-line length | ratio |
| `chseq` | Equilibrium channel slope | m/m |
| `d50` | Median channel sediment diameter | mm |
| `ch_clay` | Clay content of bank and bed material | % |
| `carbon` | Carbon content of bank and bed material | % |
| `ch_bd` | Dry bulk density of channel material | t/m³ |
| `chss` | Channel side slope | — |
| `d50_sub` | Median subsurface bed-material diameter. The bed-erosion calculation sets this field to 20 mm before use. | mm |
| `fps` | Floodplain slope | m/m |
| `fpn` | Floodplain Manning roughness coefficient | — |
| `n_conc` | Nitrogen concentration in channel-bank material | mg/kg |
| `p_conc` | Phosphorus concentration in channel-bank material | mg/kg |
| `p_bio` | Bioavailable fraction of channel-bank phosphorus | fraction |

| Field | Sediment and nutrient parameters | Units |
| --- | --- | --- |
| `id` | Channel number matching `chandeg.con` | — |
| `name` | Channel name in the sediment record | — |
| `q1_qm` | Ratio of the flow exceeded 1% of the time to mean flow | ratio |
| `rcurv_exp` | Sediment rating-curve exponent for the overbank concentration adjustment | — |
| `fp_inun_days` | Floodplain inundation days per year | days/year |
| `fp_flo_fr` | Fraction of annual flow that goes overbank | fraction |
| `wd_yr` | Channel widening parameter | channel widths/year |
| `ch_fp_w_rto` | Channel-to-floodplain width ratio | ratio |
| `ch_nsol_part` | Rate of conversion from nitrate nitrogen to organic nitrogen | h⁻¹ |
| `ch_psol_part` | Rate of conversion from soluble phosphorus to sediment-bound phosphorus | h⁻¹ |
| `n_dep_fr` | Factor controlling organic nitrogen deposition with sediment | fraction |
| `p_dep_fr` | Factor controlling sediment-bound phosphorus deposition | fraction |

The reader consumes `chk`, `cherod`, `chseq`, `carbon`, `chss`, `fps`, `fpn`, `wd_yr`, `ch_fp_w_rto`, and the sediment-block name. The checked routing calculation does not use them.

## Detailed I/O map

The [SWIFT I/O map](swift-io-map.json) provides input and output record layouts, ordered fields, types, source references, and documented units, defaults, and limits. The [paper-code commit](https://github.com/swat-model/SWIFT/commit/2579ea1a915e6bbd2def0cc9b40b106d881414f0) and the [checked main commit](https://github.com/swat-model/SWIFT/commit/a8757d43eb714128a72ef0fa3f9350f9351ca1d0) use different HRU export layouts.

| Source | Layout of an HRU entry in hru_exco.swf |
| --- | --- |
| Paper code | One HRU ID record followed by five eight-value process records. |
| Checked main | One record with the HRU ID followed by five groups of a process label and eight values. The reader consumes the labels as placeholders and uses fixed process order. |
