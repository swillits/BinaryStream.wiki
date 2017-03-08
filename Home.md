
	class BinaryStream {

	    init(destination: BinaryStreamDestination)

	    /// Determines whether the numeric types are written and read in big endian or little form. This can be changed at any time.
	    var littleEndian: Bool

	    /// Returns whether the current position is at the end of the stream
	    var isEndOfStream: Bool { get }

	    /// The length of the data in the stream.
	    var length: Int { get }

	    /// The current position of the data in the stream. Reading and writing moves the position.
	    var position: Int { get }

	    /// Depending on the stream type, setting the position past the length of the stream may:
	    /// a) fail and throw (eg, when using file destination type)
	    /// b) grow the length of the stream (eg, when using data destination type) 
	    func setPosition(_ pos: Int) throws

	    /// A simple convenience method for setPosition(position + offset)
	    func offsetPosition(_ offset: Int) throws

	    func readBytes(_ bytes: UnsafeMutableRawPointer, length: Int) throws
	    func readData(length: Int) throws -> Data
	    func readBool() throws -> Bool
	    func readFloat() throws -> Float
	    func readDouble() throws -> Double
	    func readFloat32() throws -> Float32
	    func readFloat64() throws -> Float64
	    func readUInt8() throws -> UInt8
	    func readUInt16() throws -> UInt16
	    func readUInt24() throws -> UInt32
	    func readUInt32() throws -> UInt32
	    func readUInt64() throws -> UInt64
	    func readInt8() throws -> Int8
	    func readInt16() throws -> Int16
	    func readInt32() throws -> Int32
	    func readInt64() throws -> Int64
	}

	class MutableBinaryStream : BinaryStream {

	    init(destination: MutableBinaryStreamDestination)

	    func write(data: Data) throws
	    func write(bytes: UnsafeRawPointer, length: Int) throws
	    func write(float value: Float) throws
	    func write(double value: Double) throws
	    func write(float32 value: Float32) throws
	    func write(float64 value: Float64) throws
	    func write(bool value: Bool) throws
	    func write(uint8 value: UInt8) throws
	    func write(uint16 value: UInt16) throws
	    func write(uint24 value: UInt32) throws
	    func write(uint32 value: UInt32) throws
	    func write(uint64 value: UInt64) throws
	    func write(int8 value: Int8) throws
	    func write(int16 value: Int16) throws
	    func write(int24 value: Int32) throws
	    func write(int32 value: Int32) throws
	    func write(int64 value: Int64) throws
	}

	protocol BinaryStreamDestination {
	    var isEndOfStream: Bool { get }
	    var length: Int { get }
	    var position: Int { get }
	    func setPosition(_ pos: Int) throws
	    func read(bytes: UnsafeMutableRawPointer, length: Int) throws
	    func readData(length: Int) throws -> Data
	}

	protocol MutableBinaryStreamDestination : BinaryStreamDestination {
	    func write(bytes: UnsafeRawPointer, length: Int) throws
	    func write(_ data: Data) throws
	}

	enum BinaryStreamError : Error {

	    /// Attempting to read or write data from outside the bounds of the data.
	    case outOfBounds

	    /// The destination is not resizable
	    case notResizable
	}

	extension BinaryStream {

	    /// An NSData-backed destination which cannot be resized or written to
	    class MemoryDestination : BinaryStreamDestination {

	        init(data: NSData)

	        /// Returns an immutable copy of the data.
	        var data: NSData { get }

	        /// Returns whether the current position is at the end of the stream
	        var isEndOfStream: Bool { get }

	        /// The length of the data in the stream.
	        var length: Int { get }

	        /// The current position of the data in the stream. Reading and writing moves the position.
	        fileprivate(set) fileprivate(set) var position: Int

	        /// Setting the position past the data length will throw 
	        func setPosition(_ pos: Int) throws

	        func read(bytes: UnsafeMutableRawPointer, length: Int) throws

	        func readData(length: Int) throws -> Data
	    }

	    /// An NSData-backed destination which can be written to, an *may* be resizable if initialized to be so.
	    class MutableMemoryDestination : MemoryDestination, MutableBinaryStreamDestination {

	        /// Initializes a writable, but not resizable, destination
	        override init(data: NSData)

	        /// Initializes a writable and resizable, destination
	        init(data: NSMutableData, resizable: Bool)

	        override var data: NSData { get }

	        /// Returns the underlying mutable data of the destination.
	        /// Be sure to correctly update the position of the destination
	        /// if you modify the length of the mutable data to be shorter
	        /// than the current position's value.
	        var mutableData: NSMutableData { get }

	        /// The length of the data in the stream.
	        func setLength(_ length: Int) throws

	        /// Setting the position past the current length will grow the length of the stream. 
	        override func setPosition(_ pos: Int) throws

	        func write(_ data: Data)

	        func write(bytes: UnsafeRawPointer, length: Int)
	    }
	}

	extension BinaryStream {
	    func readUTF8String() throws -> String
	}

	extension MutableBinaryStream {
	    func writeUTF8String(_ string: String) throws
	}
