
AccessModifierOffset: -3
AlignAfterOpenBracket: Align
AlignConsecutiveAssignments: None
# This would be nice to have but seems to also (mis)align function parameters
AlignConsecutiveDeclarations: None
AlignEscapedNewlines: Left
AlignOperands:   true
AlignTrailingComments: true
AllowAllParametersOfDeclarationOnNextLine: true
AllowShortBlocksOnASingleLine: Never
AllowShortCaseLabelsOnASingleLine: true
AllowShortEnumsOnASingleLine: false
AllowShortFunctionsOnASingleLine: Inline
AllowShortIfStatementsOnASingleLine: false
AllowShortLoopsOnASingleLine: false
# This option is "deprecated and is retained for backwards compatibility."
# AlwaysBreakAfterDefinitionReturnType: None
AlwaysBreakAfterReturnType: None
AlwaysBreakBeforeMultilineStrings: false
AlwaysBreakTemplateDeclarations: Yes
BinPackArguments: true
BinPackParameters: true
BraceWrapping:
  AfterClass:      false
  AfterControlStatement: Never
  AfterEnum:       false
  AfterFunction:   true
  AfterNamespace:  false
  AfterObjCDeclaration: false
  AfterStruct:     false
  AfterUnion:      false
  BeforeCatch:     false
  BeforeElse:      false
  IndentBraces:    false
BreakBeforeBinaryOperators: None
BreakBeforeBraces: Custom
BreakBeforeTernaryOperators: true
BreakConstructorInitializersBeforeComma: false
ColumnLimit:     120
CommentPragmas:  '^ IWYU pragma:'
ConstructorInitializerAllOnOneLineOrOnePerLine: true
ConstructorInitializerIndentWidth: 3
ContinuationIndentWidth: 3
Cpp11BracedListStyle: true
DerivePointerAlignment: false
DisableFormat:   false
ExperimentalAutoDetectBinPacking: false
ForEachMacros:   [ foreach, Q_FOREACH, BOOST_FOREACH ]
IndentCaseLabels: true 
IndentWidth:     3
IndentWrappedFunctionNames: true 
KeepEmptyLinesAtTheStartOfBlocks: true
MacroBlockBegin: ''
MacroBlockEnd:   ''
MaxEmptyLinesToKeep: 1
NamespaceIndentation: on
ObjCBlockIndentWidth: 3
ObjCSpaceAfterProperty: false
ObjCSpaceBeforeProtocolList: true
PenaltyBreakBeforeFirstCallParameter: 19
PenaltyBreakComment: 300
PenaltyBreakFirstLessLess: 120
PenaltyBreakString: 1000
PenaltyExcessCharacter: 1000000
PenaltyReturnTypeOnItsOwnLine: 10
PointerAlignment: Right
ReflowComments: true
SortIncludes: Never
SpaceAfterCStyleCast: false
SpaceBeforeAssignmentOperators: true
# You want this : enable it if you have https://reviews.llvm.org/D32525
# SpaceBeforeColon: false
SpaceBeforeParens: ControlStatements
SpaceInEmptyParentheses: false
SpacesBeforeTrailingComments: 1
SpacesInAngles:  false
SpacesInContainerLiterals: true
SpacesInCStyleCastParentheses: false
SpacesInParentheses: false
SpacesInSquareBrackets: false
Standard:        c++17
TabWidth:        3
UseTab:          Never

# Order alphabetically and by generality the included header files.
IncludeCategories:
  - Regex:           '^"[^/]+\"'
    Priority:        10
  - Regex:           '^("|<)T'
    Priority:        12
  - Regex:           '^"ROOT/'
    Priority:        15
  - Regex:           '^"cling/'
    Priority:        20
  - Regex:           '^"clang/'
    Priority:        30
  - Regex:           '^"llvm/'
    Priority:        40
  - Regex:           '^<'
    Priority:        50
AccessModifierOffset: -3
AlignAfterOpenBracket: Align
AlignConsecutiveAssignments: None
# This would be nice to have but seems to also (mis)align function parameters
AlignConsecutiveDeclarations: None
AlignEscapedNewlines: Left
AlignOperands:   true
AlignTrailingComments: true
AllowAllParametersOfDeclarationOnNextLine: true
AllowShortBlocksOnASingleLine: Never
AllowShortCaseLabelsOnASingleLine: true
AllowShortEnumsOnASingleLine: false
AllowShortFunctionsOnASingleLine: Inline
AllowShortIfStatementsOnASingleLine: false
AllowShortLoopsOnASingleLine: false
# This option is "deprecated and is retained for backwards compatibility."
# AlwaysBreakAfterDefinitionReturnType: None
AlwaysBreakAfterReturnType: None
AlwaysBreakBeforeMultilineStrings: false
AlwaysBreakTemplateDeclarations: Yes
BinPackArguments: true
BinPackParameters: true
BraceWrapping:
  AfterClass:      false
  AfterControlStatement: Never
  AfterEnum:       false
  AfterFunction:   true
  AfterNamespace:  false
  AfterObjCDeclaration: false
  AfterStruct:     false
  AfterUnion:      false
  BeforeCatch:     false
  BeforeElse:      false
  IndentBraces:    false
BreakBeforeBinaryOperators: None
BreakBeforeBraces: Custom
BreakBeforeTernaryOperators: true
BreakConstructorInitializersBeforeComma: false
ColumnLimit:     120
CommentPragmas:  '^ IWYU pragma:'
ConstructorInitializerAllOnOneLineOrOnePerLine: true
ConstructorInitializerIndentWidth: 3
ContinuationIndentWidth: 3
Cpp11BracedListStyle: true
DerivePointerAlignment: false
DisableFormat:   false
ExperimentalAutoDetectBinPacking: false
ForEachMacros:   [ foreach, Q_FOREACH, BOOST_FOREACH ]
IndentCaseLabels: false
IndentWidth:     3
IndentWrappedFunctionNames: false
KeepEmptyLinesAtTheStartOfBlocks: true
MacroBlockBegin: ''
MacroBlockEnd:   ''
MaxEmptyLinesToKeep: 1
NamespaceIndentation: None
ObjCBlockIndentWidth: 3
ObjCSpaceAfterProperty: false
ObjCSpaceBeforeProtocolList: true
PenaltyBreakBeforeFirstCallParameter: 19
PenaltyBreakComment: 300
PenaltyBreakFirstLessLess: 120
PenaltyBreakString: 1000
PenaltyExcessCharacter: 1000000
PenaltyReturnTypeOnItsOwnLine: 10
PointerAlignment: Right
ReflowComments: true
SortIncludes: Never
SpaceAfterCStyleCast: false
SpaceBeforeAssignmentOperators: true
# You want this : enable it if you have https://reviews.llvm.org/D32525
# SpaceBeforeColon: false
SpaceBeforeParens: ControlStatements
SpaceInEmptyParentheses: false
SpacesBeforeTrailingComments: 1
SpacesInAngles:  false
SpacesInContainerLiterals: true
SpacesInCStyleCastParentheses: false
SpacesInParentheses: false
SpacesInSquareBrackets: false
Standard:        c++17
TabWidth:        3
UseTab:          Never

# Order alphabetically and by generality the included header files.
IncludeCategories:
  - Regex:           '^"[^/]+\"'
    Priority:        10
  - Regex:           '^("|<)T'
    Priority:        12
  - Regex:           '^"ROOT/'
    Priority:        15
  - Regex:           '^"cling/'
    Priority:        20
  - Regex:           '^"clang/'
    Priority:        30
  - Regex:           '^"llvm/'
    Priority:        40
  - Regex:           '^<'
    Priority:        50
lcgdict>

  <class name="edm::ModuleTime" ClassVersion="10">
   <version ClassVersion="10" checksum="1426984345"/>
  </class>
  <class name="std::vector<edm::ModuleTime>"/>
  <class name="edm::EventTime" ClassVersion="10">
   <version ClassVersion="10" checksum="4025404982"/>
  </class>
  <class name="edm::Wrapper<edm::EventTime>" splitLevel="0"/>

  <class name="HLTPerformanceInfo" ClassVersion="10">
   <version ClassVersion="10" checksum="3666102048"/>
  </class>
  <class name="edm::Wrapper<HLTPerformanceInfo >" splitLevel="0"/>

  <class name="HLTPerformanceInfo::Module" ClassVersion="10">
   <version ClassVersion="10" checksum="3885654529"/>
  </class>
  <class name="std::vector<HLTPerformanceInfo::Module>"/>
  <class name="std::vector<HLTPerformanceInfo::Module>::const_iterator"/>

  <class name="HLTPerformanceInfo::Path" ClassVersion="11">
   <version ClassVersion="10" checksum="3100415018"/>
   <version ClassVersion="11" checksum="131259281"/>
  </class>
  <class name="std::vector<HLTPerformanceInfo::Path>"/>
  <class name="std::vector<HLTPerformanceInfo::Path>::const_iterator"/>


  <class name="std::vector<edm::Ref<std::vector<reco::RecoEcalCandidate>,reco::RecoEcalCandidate,edm::refhelper::FindUsingAdvance<std::vector<reco::RecoEcalCandidate>,reco::RecoEcalCandidate> > >"/>
  <class name="std::vector<edm::Ref<std::vector<reco::Electron>,reco::Electron,edm::refhelper::FindUsingAdvance<std::vector<reco::Electron>,reco::Electron> > >"/>
  <class name="std::vector<edm::Ref<std::vector<reco::RecoChargedCandidate>,reco::RecoChargedCandidate,edm::refhelper::FindUsingAdvance<std::vector<reco::RecoChargedCandidate>,reco::RecoChargedCandidate> > >"/>

  <class name="std::vector<edm::Ref<std::vector<reco::PFTau>,reco::PFTau,edm::refhelper::FindUsingAdvance<std::vector<reco::PFTau>,reco::PFTau> > >"/>

  <enum name="trigger::TriggerObjectType" />
  <class name="std::vector<trigger::TriggerObjectType>" />
  <class name="std::vector<trigger::TriggerObjectType>::const_iterator" />

  <class name="trigger::TriggerObject" ClassVersion="10">
   <version ClassVersion="10" checksum="2923979599"/>
  </class>

  <class name="trigger::TriggerObjectCollection"/>
  <class name="trigger::TriggerRefsCollections" ClassVersion="18">
   <version ClassVersion="18" checksum="1144412089"/>
   <version ClassVersion="17" checksum="2974272653"/>
   <version ClassVersion="16" checksum="3574724031"/>
   <version ClassVersion="15" checksum="1920377523"/>
   <version ClassVersion="14" checksum="874193725"/>
   <version ClassVersion="13" checksum="3831523881"/>
   <version ClassVersion="12" checksum="4231679693"/>
  </class>
  <class name="trigger::TriggerFilterObjectWithRefs" ClassVersion="17">
   <version ClassVersion="17" checksum="3541298866"/>
   <version ClassVersion="16" checksum="1634484558"/>
   <version ClassVersion="15" checksum="2946786356"/>
   <version ClassVersion="14" checksum="4087045168"/>
   <version ClassVersion="13" checksum="2951644382"/>
   <version ClassVersion="12" checksum="2645314434"/>
   <version ClassVersion="11" checksum="1437602318"/>
   <version ClassVersion="10" checksum="1741228815"/>
  </class>

  <class name="trigger::TriggerEvent::TriggerFilterObject" ClassVersion="10">
   <version ClassVersion="10" checksum="886279077"/>
  </class>
  <class name="std::vector<trigger::TriggerEvent::TriggerFilterObject>"/>
  <class name="trigger::TriggerEvent" ClassVersion="11">
   <version ClassVersion="11" checksum="3351458717"/>
   <version ClassVersion="10" checksum="1112210423"/>
  </class>
  <class name="trigger::TriggerEventWithRefs::TriggerFilterObject" ClassVersion="18">
   <version ClassVersion="18" checksum="3279814163"/>
   <version ClassVersion="17" checksum="3926145865"/>
   <version ClassVersion="16" checksum="752200108"/>
   <version ClassVersion="15" checksum="450435068"/>
   <version ClassVersion="14" checksum="1673531968"/>
   <version ClassVersion="13" checksum="1672519577"/>
   <version ClassVersion="12" checksum="2301242282"/>
  </class>
  <class name="std::vector<trigger::TriggerEventWithRefs::TriggerFilterObject>"/>
  <class name="trigger::TriggerEventWithRefs" ClassVersion="17">
   <version ClassVersion="17" checksum="482613136"/>
   <version ClassVersion="16" checksum="3502028356"/>
   <version ClassVersion="15" checksum="3947606822"/>
   <version ClassVersion="14" checksum="2001321210"/>
   <version ClassVersion="13" checksum="1258968436"/>
   <version ClassVersion="12" checksum="3347721344"/>
   <version ClassVersion="11" checksum="2025606788"/>
   <version ClassVersion="10" checksum="4075310205"/>
  </class>

  <class name="edm::Wrapper<trigger::TriggerObjectCollection>" splitLevel="0"/>
  <class name="edm::Wrapper<trigger::TriggerFilterObjectWithRefs>" splitLevel="0"/>
  <class name="edm::Wrapper<trigger::TriggerEvent>" splitLevel="0"/>
  <class name="edm::Wrapper<trigger::TriggerEventWithRefs>" splitLevel="0"/>

  <class name="std::map<std::string,std::vector<unsigned int> >"/>
  <class name="trigger::HLTPrescaleTable" ClassVersion="10">
   <version ClassVersion="10" checksum="2181075001"/>
  </class>
  <class name="edm::Wrapper<trigger::HLTPrescaleTable>"/>
  
  <class name="trigger::EgammaObject" ClassVersion="3">
   <version ClassVersion="3" checksum="2024664439"/>
  </class>
  <class name="std::vector<trigger::EgammaObject>"/>
  <class name="edm::Wrapper<std::vector<trigger::EgammaObject> >"/>
  <class name="edm::Ref<std::vector<trigger::EgammaObject>,trigger::EgammaObject,edm::refhelper::FindUsingAdvance<std::vector<trigger::EgammaObject>,trigger::EgammaObject> >"/>
  <class name="edm::RefProd<std::vector<trigger::EgammaObject> >"/>
  <class name="edm::RefVector<std::vector<trigger::EgammaObject>,trigger::EgammaObject,edm::refhelper::FindUsingAdvance<std::vector<trigger::EgammaObject>,trigger::EgammaObject> >"/>
  <class name="edm::Wrapper<edm::RefVector<std::vector<trigger::EgammaObject>,trigger::EgammaObject,edm::refhelper::FindUsingAdvance<std::vector<trigger::EgammaObject>,trigger::EgammaObject> > >"/>
  <class name="std::vector<edm::Ref<std::vector<trigger::EgammaObject>,trigger::EgammaObject,edm::refhelper::FindUsingAdvance<std::vector<trigger::EgammaObject>,trigger::EgammaObject> > >"/>
  <class name="edm::Wrapper<std::vector<edm::Ref<std::vector<trigger::EgammaObject>,trigger::EgammaObject,edm::refhelper::FindUsingAdvance<std::vector<trigger::EgammaObject>,trigger::EgammaObject> > > >"/>

</lcgdict>
#include <TInterpreter.h>
#include <TFile.h>
#include <TTree.h>
#include <iostream>

void write_tree(const char *datasetname, const char *filename)
{
    auto f = std::make_unique<TFile>(filename, "recreate");
    auto t = std::make_unique<TTree>(datasetname, datasetname);

    gInterpreter->ProcessLine("MyEvent myEvt{};");
    std::unique_ptr<TInterpreterValue> v = gInterpreter->MakeInterpreterValue();
    gInterpreter->Evaluate("myEvt", *v);
    void *voidPtr = v->GetAsPointer();
    t->Branch("evt", "MyEvent", &voidPtr);
    t->Fill();
    f->Write();
}

void read_tree(const char *datasetname, const char *filename)
{
    auto f = std::make_unique<TFile>(filename);
    std::unique_ptr<TTree> t{f->Get<TTree>(datasetname)};

    t->Print();
    t->Scan();
}

void generate_class()
{
    gInterpreter->Declare(R"(
        struct MyEvent{
            int evtId{42};
            std::vector<int> charge{1, -1, 1};
            std::vector<float> pt{5, 10, 15};
            std::vector<float> eta{0, 1, 2};
            std::map<short, short> map{{1, 1}, {2, 2}, {3, 3}};
        };
        )");
}

int main()
{
    auto tree_name{"tree"};
    auto tree_file{"tree.root"};
    generate_class();

    std::cout << "Storing TTree with TTree\n\n";
    write_tree(tree_name, tree_file);
    std::cout << "Reading TTree with TTree\n";
    read_tree(tree_name, tree_file);
}49 1520 5865914 
