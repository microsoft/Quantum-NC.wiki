This repository defines several NuGet packages for use in non-commercial research:

- [**Microsoft.Quantum.Research**](https://www.nuget.org/packages/Microsoft.Quantum.Research): A single metapackage for all non-commercial research functionality offered with the Quantum Development Kit.
- [**Microsoft.Quantum.Research.Chemistry**](https://www.nuget.org/packages/Microsoft.Quantum.Research.Chemistry): Additional functions and operations for working with optimized Jordan–Wigner transformations in chemistry applications.
- [**Microsoft.Quantum.Research.Characterization**](https://www.nuget.org/packages/Microsoft.Quantum.Research.Characterization): Advanced iterative phase estimation functions and operations.

Each of these packages provides Q# functions, operations, and user-defined types in namespaces beginning with `Microsoft.Quantum.Research`, paralleling the functions, operations, and user-defined types in the [open-source Q# libraries](https://github.com/microsoft/QuantumLibraries/) provided with the Quantum Development Kit.
For example, the functionality exposed by the [**Microsoft.Quantum.Research.Chemistry**](https://www.nuget.org/packages/Microsoft.Quantum.Research.Chemistry/) package is provided in the [`Microsoft.Quantum.Research.Chemistry`](https://docs.microsoft.com/qsharp/api/qsharp/microsoft.quantum.research.chemistry) namespace, and extends the functionality provided by the [**Microsoft.Quantum.Chemistry** package](https://www.nuget.org/packages/Microsoft.Quantum.Chemistry/) in the [`Microsoft.Quantum.Chemistry` namespace](https://docs.microsoft.com/qsharp/api/qsharp/microsoft.quantum.chemistry).

For more details, see the [API reference documentation](https://docs.microsoft.com/qsharp/api/qsharp/) for each namespace beginning with the `Microsoft.Quantum.Research` prefix.
