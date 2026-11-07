# GitHub Copilot Instructions for RimWorld Mod: Insulation (Continued)

## Mod Overview and Purpose
Insulation (Continued) is a mod for RimWorld that updates and enhances the original Insulation mod by pelador. It provides thermal insulation properties for building structures such as walls and doors. The mod supports various other mods, including Doors Expanded, Secret Passage Doors, Open The Windows, Save Our Ship 2 via CMaia, Dubs Bad Hygiene, Fertile Fields, and BambooFiber from Primitive Workbenches.

## Key Features and Systems
- **Thermal Insulation**: Adds insulation materials (Neolithic, Medieval, Industrial, Spacer) that reduce heat transfer rates.
- **Building Structures**: Different insulation slabs and doors for various tech levels.
- **Research Projects**: Separate tab for insulation research.
- **Architect Menu**: Separate area for insulation structures in the architect menu.
- **Mod Options**: Allows tweaking of insulation effectiveness.
- **Compatibility**: Supports multiple other mods, enhancing their functionality.

## Coding Patterns and Conventions
- **C# Files**: Use standard C# conventions with proper naming, comments, and structure.
- **HarmonyPatching.cs**: Contains Harmony patches for modifying RimWorld game mechanics.
- **Controller.cs**: Handles mod settings and settings window.
- **RoomTempTracker_*.cs**: Postfix patches for temperature tracking and equalization.

## XML Integration
- **Defs**: XML files define various game elements such as ThingDefs, RecipeDefs, ResearchProjectDefs, and ResearchTabDefs.
- **Materials**: Insulation slabs and recipes are defined in separate XML files.
- **Doors**: Insulation doors are defined in separate XML files.

## Harmony Patching
- **HarmonyPatching.cs**: Contains the main Harmony patches for the mod.
- **Postfix Patches**: Used to modify the behavior of existing methods in RimWorld.

## Suggestions for Copilot
- **C# Code Snippets**: Provide examples of Harmony patches and controller code.
- **XML Defs**: Offer snippets for creating new ThingDefs, RecipeDefs, and ResearchProjectDefs.
- **Mod Compatibility**: Include examples of how to integrate with other mods.
- **Error Handling**: Provide suggestions for debugging and error reporting.

## Example Code Snippets
### Harmony Patch Example (HarmonyPatching.cs)
csharp
using HarmonyLib;
using Verse;

public class HarmonyPatching
{
    [HarmonyPatch(typeof(Building_Roof), "get_ThermalConductivity")]
    public static class Building_Roof_get_ThermalConductivity_Patch
    {
        public static void Postfix(ref float __result)
        {
            __result *= 0.5f; // Modify thermal conductivity
        }
    }
}


### XML Def Example (Defs_INSSlab_Hyper.xml)
xml
<Defs>
    <RecipeDef>
        <defName>Recipe_INSSlab_Hyper</defName>
        <label>Hyper Slab</label>
        <workAmount>100</workAmount>
        <products>
            <li>
                <thingDef>INSSlab_Hyper</thingDef>
                <count>1</count>
            </li>
        </products>
        <ingred>
            <thingDef>Hyperweave</thingDef>
            <count>2</count>
        </ingred>
        <ingred>
            <thingDef>Plasteel</thingDef>
            <count>1</count>
        </ingred>
        <ingred>
            <thingDef>Neutroamine</thingDef>
            <count>1</count>
        </ingred>
    </RecipeDef>
    <ThingDef>
        <defName>INSSlab_Hyper</defName>
        <label>Hyper Slab</label>
        <category>Building</category>
        <thingClass>Building_Insulation</thingClass>
        <insulationValue>10</insulationValue>
    </ThingDef>
</Defs>


## Conclusion
This mod enhances the building mechanics of RimWorld by introducing thermal insulation materials. By following the coding patterns and conventions provided, you can effectively contribute to or extend the functionality of this mod. For any issues or questions, please use the Discord channel for error reporting or the GitHub repository for solutions.

## Project Solution Guidelines
- Relevant mod XML files are included as Solution Items under the solution folder named XML, these can be read and modified from within the solution.
- Use these in-solution XML files as the primary files for reference and modification.
- The `.github/copilot-instructions.md` file is included in the solution under the `.github` solution folder, so it should be read/modified from within the solution instead of using paths outside the solution. Update this file once only, as it and the parent-path solution reference point to the same file in this workspace.
- When making functional changes in this mod, ensure the documented features stay in sync with implementation; use the in-solution `.github` copy as the primary file.
- In the solution is also a project called Assembly-CSharp, containing a read-only version of the decompiled game source, for reference and debugging purposes.
- For any new documentation, update this copilot-instructions.md file rather than creating separate documentation files.


## Hard rules (must follow)
- Do NOT run commands that modify the repo (no git commit, git apply, dotnet format) unless explicitly asked.
- Prefer minimal reads: read only the smallest code region needed (around the suspicious lines).
- When mentioning SonarQube issues, automatically use the SonarQube MCP service to fetch and address issues instead of making inferred fixes without querying SonarQube first.
- When mentioning the rimworld log, automatically use the Rimworld MCP service to fetch the log.

